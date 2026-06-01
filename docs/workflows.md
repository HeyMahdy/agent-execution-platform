# Core Execution Model Specifications

This document defines the structural entities of the Agent Execution Platform core engine. To ensure absolute decoupling of blueprint design from runtime instances, the system strictly separates static definitions (**Workflows**) from dynamic runtime states (**Executions**).

---

## 1. What is a Workflow?

A **Workflow** is a static, immutable blueprint representing a directed graph of processing steps. It defines the business logic or agentic routine that transforms an initial input schema into a final structured output through a controlled sequence of executions.

A Workflow is stateless and does not execute code independently. It serves strictly as the schema definitions queried by the execution workers.

### Essential Properties
Every Workflow instance stored within the system configuration database must contain the following fields:

* **`id`** (`UUID`): A unique identifier for the workflow blueprint.
* **`name`** (`String`): The human-readable identifier (e.g., `ClaimReviewWorkflow`).
* **`version`** (`Integer`): Auto-incrementing version control number to handle logic updates without breaking active runtimes.
* **`input_schema`** (`JSON Schema`): Strict structure validation required to trigger an execution.
* **`output_schema`** (`JSON Schema`): Expected output format guaranteed upon successful completion.
* **`nodes`** (`Map[NodeID, Node]`): A map of all execution steps within the graph.
* **`transitions`** (`List[Transition]`): A collection of edges defining how the engine moves from one node identifier to another.

### Structural Example: `ClaimReviewWorkflow`

[START] ──> [Extract (LLM)] ──> [PolicyCheck (Tool)] ──> [FraudCheck (Condition)] ──> [Decision] ──> [END]

---

## 2. What is an Execution?

An **Execution** is a single running runtime instance of a specific Workflow version. While the Workflow acts as the static definition class, the Execution acts as the instantiated, stateful object living in the active system memory and persistent state storage.

If five users concurrently process five distinct documents through the same workflow, the platform spins up **five completely isolated Executions**.

### Essential Properties
An active Execution tracks runtime metrics, progression, and internal context mutations continuously:

* **`execution_id`** (`UUID`): A unique identifier tracking this specific instance run.
* **`workflow_id`** (`UUID`): Foreign key link pointing directly to the immutable Workflow blueprint.
* **`workflow_version`** (`Integer`): Fastened version lock to ensure logic updates during a long-running execution do not cause mid-flight execution crashes.
* **`current_node_id`** (`NodeID`): Pointer to the specific node currently under execution or awaiting manual intervention.
* **`status`** (`Enum`): The overarching state of the instance (`CREATED`, `RUNNING`, `WAITING`, `FAILED`, `COMPLETED`).
* **`context`** (`JSONB`): The execution's native database-persisted memory (see `docs/state_machine.md` for structure).

### Structural Example: Active Execution (`Execution #123`)

```json
{
  "execution_id": "8f3b2a1a-4c2d-4e6f-8a0b-1c2d3e4f5a6b",
  "workflow_id": "ca761234-90ab-cdef-1234-567890abcdef",
  "workflow_version": 1,
  "current_node_id": "node_fraud_check_01",
  "status": "RUNNING",
  "context": {
    "input": {
      "raw_text": "Claim application string..."
    },
    "node_outputs": {
      "node_extract_01": {
        "extracted_amount": 1500,
        "policy_id": "POL-99"
      },
      "node_policy_check_01": {
        "is_active": true,
        "max_coverage": 2000
      }
    },
    "variables": {},
    "metadata": {
      "triggered_by": "user_id_894",
      "start_time": "2026-06-02T01:30:00Z"
    }
  }
}



## 3. What is a Node?

A **Node** represents an isolated processing unit within a Workflow. It is a single functional brick responsible for receiving a subset of data from the shared execution context, executing its native logic block, and returning a controlled payload back to the engine.

The platform recognizes exactly **four allowable node types**. Any graph built with unlisted node variants will fail schema validation during ingestion.

---

### The 4 Allowable Node Types

#### I. LLM Node
An execution block that leverages large language models for non-deterministic analytical tasks.
* **Primary Roles:** Open-ended reasoning, unstructured data extraction, intent classification, and content transformation.
* **Execution Rule:** Accepts raw or prompt-templated inputs, dispatches them to specified upstream LLM APIs, and schemas the text response into structured objects.

#### II. Tool Node
A deterministic code container engineered to execute programmatic tasks.
* **Primary Roles:** Performing outbound REST API calls, executing raw SQL queries against production database connections, scraping web resources, or invoking isolated shell commands.
* **Execution Rule:** Runs strictly inside a sandboxed execution runtime environment to isolate code bugs from the primary core platform cluster.

#### III. Condition Node
A branching gateway node containing no processing engine or external connections.
* **Primary Roles:** Evaluates conditional boolean expressions or matching structures to determine graph path redirection.
* **Execution Rule:** Reads the current values inside the execution `context` object, evaluates them against pre-configured rules, and outputs a target `NodeID` string to alter the downstream path.

#### IV. Human Node
A purposeful structural checkpoint designed to gracefully pause automated flows.
* **Primary Roles:** Implementing strict gatekeeping for risky operations, requiring manual invoice approvals, or introducing manual content proofing steps.
* **Execution Rule:** Changes the overarching execution state instantly to `WAITING`, releases worker process memory blocks, and stores state data securely inside Postgres until external manual signals re-queue the run instance.