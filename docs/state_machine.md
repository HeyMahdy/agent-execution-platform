Here is the complete, production-grade template for your `docs/state_machine.md` file. It establishes the precise operational lifecycle, the immutable state progression rules, and the exact JSON schema for your system's data engine (the `Context Object`).

---

```markdown
# Execution Lifecycle and State Machine Specification

This document governs the state machine mechanics, step lifecycles, execution flow paths, and structural context properties of the Agent Execution Platform core engine. Every worker process must strictly comply with these state transition rules to guarantee crash resilience and precise execution traces.

---

## 1. Execution States (The Overarching Lifecycle)

An **Execution** represents the macro-level instance lifecycle. It moves through five distinct sequential or terminal states:


```

[CREATED] ──> [RUNNING] ──> [COMPLETED]
│  ▲
▼  │
[WAITING] ──> [FAILED] (Can drop to FAILED from RUNNING/WAITING)

```

* **`CREATED`**: The execution record has been initialized in the PostgreSQL database with its initial input schema. It is enqueued in Redis but has not yet been processed by a worker node.
* **`RUNNING`**: A background worker process has claimed the execution job from the queue and is actively evaluating nodes and moving down the graph edges.
* **`WAITING`**: The execution has safely paused. This occurs natively when hitting a **Human Node** or awaiting external webhook responses. The engine serializes the complete memory state to Postgres, removes the active task from memory, and frees up the worker thread.
* **`FAILED`**: A terminal state triggered when an unhandled code exception occurs, an LLM API permanently times out, or a downstream worker crashes past its maximum retry threshold.
* **`COMPLETED`**: A terminal state reached when the execution engine hits a path with no subsequent valid transition rule (the `END` state), returning the structural output data back to the caller.

---

## 2. Step Lifecycle (The Micro-Level Node States)

While the execution state tracks the entire graph runtime, each individual **Node** possesses its own atomic lifecycle tracker. This is saved directly into the metadata tracing table for observability:

* **`PENDING`**: The node is waiting in line to be executed.
* **`RUNNING`**: The engine is currently executing this node's internal logic block (e.g., awaiting an LLM token generation stream or firing an outbound REST API call).
* **`SUCCESS`**: The node executed without errors, validated its schema payload, and committed its results to the execution context.
* **`FAILED`**: The node encountered an unhandled exception or hit an internal timeout boundary.

---

## 3. The "Context Object" Schema (System Memory)

The **Context Object** acts as the single source of truth and global memory space for an execution instance. It is stored natively as a `JSONB` column inside the PostgreSQL database and flows systematically through every node during execution.

### Structural Schema

```json
{
  "input": {},
  "node_outputs": {},
  "variables": {},
  "metadata": {}
}

```

### Field Definitions

* **`input`** (`Object`): The immutable data payload supplied by the client during initialization. It matches the workflow's strict `input_schema`.
* **`node_outputs`** (`Map[NodeID, Object]`): A keyed map where every successfully executed node appends its final output payload. This gives downstream nodes access to historical steps (e.g., `node_outputs.node_extract_01.amount`).
* **`variables`** (`Object`): A mutable key-value workspace allowing agents or custom tool containers to write global flags or operational parameters that persist across steps.
* **`metadata`** (`Object`): Operational tracking indicators such as execution executioners, step counters, retry metrics, timestamp arrays, and total token usage logs.

---

## 4. Full Execution Flow Path

When a worker process retrieves an execution container from the queue, it executes this explicit event sequence loop:

1. **Load State**: Fetch the target `execution_id` from the database, locking the row to isolate processing threads. Initialize the active graph context using the latest saved state.
2. **Set Head Pointer**: If entering a fresh initialization run, set `current_node_id = START`. Otherwise, load the checkpointed node string.
3. **Transition to RUNNING**: Mutate the macro execution state property to `RUNNING` and write the change immediately to PostgreSQL.
4. **Execute Node**: Look up the node configuration from the static workflow layout and run its code execution loop based on its structural type (`LLM`, `Tool`, `Condition`, `Human`).
5. **Commit Output**: Write the node's returned payload directly into `context.node_outputs[current_node_id]` and mark the step lifecycle status as `SUCCESS`.
6. **Evaluate Transition Rules**: Analyze the transition parameters configured on the current node to resolve the next destination `NodeID`.
7. **Persist State Checkpoint**: Issue a raw SQL command updating the database row with the mutated `context` block and the newly resolved `current_node_id`. This creates a solid checkpoint for crash recovery.
8. **Loop or Terminate**:
* If the next resolved identity is a valid node string, re-execute from **Step 4**.
* If the state changes to `WAITING` (Human node triggered), halt execution, release memory references, and terminate the worker thread.
* If the next resolved node points to `END`, update the execution status to `COMPLETED` and exit cleanly.



---

## 5. Transition Rules

Transition rules dictate exactly how the execution engine routes processing authority from node to node. The platform enforces two exclusive transition paradigms:

### I. Static Transitions

A deterministic, single-path transition string linking Node A directly to Node B.

* *Example Configuration:* `"transitions": [{"from": "node_extract", "to": "node_policy_check"}]`
* *Engine Rule:* As soon as `node_extract` registers a `SUCCESS` step status, the head pointer automatically shifts to `node_policy_check`.

### II. Conditional Transitions

A dynamic routing block evaluated at runtime based on the state elements living inside the `context` object.

* *Example Configuration:*
```json
{
  "from": "node_fraud_check",
  "type": "conditional",
  "rules": [
    { "condition": "context.node_outputs.node_fraud_check.score > 0.7", "to": "node_human_approval" },
    { "condition": "default", "to": "node_decision" }
  ]
}

```


* *Engine Rule:* The engine runs an expression parser against the current properties of the `context` object. It maps to the target node identifier linked to the first statement returning `true`. If no custom rules evaluate to true, the engine falls back to the configured `default` pathway destination.

```

***

Drop this text block directly into your `docs/state_machine.md` file. It gives your backend a robust blueprint for handling parallel workflows, pausing for human inputs, and maintaining state stability.

Once this is saved, let me know when you want to write the final document file: **Task C: Create `docs/execution_engine.md`**.

```