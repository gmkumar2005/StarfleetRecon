# StarfleetRecon

### AI Fleet Exploration & Experimentation

**StarfleetRecon** is an experimental landing party exploring the behavior of coordinated AI agent fleets. It investigates how agents collaborate, delegate, execute and complete tasks when operating under manually controlled and autonomous workflows.

The project begins with relatively simple tasks and progressively explores more sophisticated agent coordination patterns, workflow controls and execution models.

> Explore first. Measure behavior. Document findings. Refine architecture.

---

## 1. Mission

The mission of StarfleetRecon is to understand how an AI agent fleet behaves when responsibilities, task dependencies, execution sequences and approval boundaries are explicitly defined.

Rather than assuming that multi-agent orchestration works as expected, StarfleetRecon uses controlled experiments to observe actual runtime behavior, identify limitations and evaluate architectural alternatives.

The initial focus is on comparing:

- Manually orchestrated agent workflows.
- Autonomous, dependency-driven workflows.
- Hybrid workflows combining automation and human intervention.

## 2. Exploration Objectives

StarfleetRecon investigates the following areas:

| Exploration area | Objective |
|---|---|
| Agent coordination | Understand how agents are spawned, monitored and coordinated. |
| Role specialization | Evaluate common agent roles and specialist OMP subagents. |
| Task lifecycle | Explore Bead creation, assignment, dependencies and completion. |
| Workflow orchestration | Compare manual, autonomous and hybrid execution. |
| Delegation | Understand how agents delegate work to OMP subagents. |
| Human oversight | Evaluate automatic verification and manual approval gates. |
| Completion detection | Investigate reliable identification of completed work. |
| Context management | Explore agent context consumption, cycling and workload distribution. |
| Recovery | Evaluate handling of failed, interrupted and stalled tasks. |
| Traceability | Maintain evidence, execution history and reproducible findings. |

## 3. Technology Stack

StarfleetRecon uses the following technologies as its initial experimental foundation.

| Component | Technology | Responsibility |
|---|---|---|
| Agent orchestration | NTM | Spawn, assign, monitor and coordinate agents. |
| Agent execution runtime | OMP | Execute agent roles and manage specialist subagents. |
| Task management | Beads (`br`) | Track tasks, dependencies, ownership and lifecycle. |
| Agent communication | MCP Agent Mail | Explore communication and coordination between agents. |
| Documentation | Markdown | Maintain trackers, journals, findings and decisions. |
| Local AI infrastructure | OMLX / ACFS | Explore local LLM execution and supporting infrastructure. |

The technology list describes the exploration environment, not a declaration that every component is required in every experiment.

## 4. Initial Runtime Architecture

The initial architecture separates orchestration, task management and task execution.

```text
                       HUMAN
                         |
                         v
                  BEADS (br)
              Epic / Seed / Tasks
                         |
                         v
                  NTM ORCHESTRATOR
              Spawn / Assign / Watch
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          RIKER       RIKER       RIKER
          Agent 1     Agent 2     Agent 3
             |           |           |
             +-----------+-----------+
                         |
                         v
                   OMP SUBAGENTS
                         |
              +----------+----------+
              |          |          |
              v          v          v
            BRENT     LA FORGE    PICARD
            Planning   Execution   Final Review
              |          |          |
              +----------+----------+
                         |
                         v
                  BEADS + DOCUMENTS
                         |
                         v
                  HUMAN APPROVAL
```

This is the initial conceptual architecture. Runtime behavior and actual agent handoffs must be validated through experiments.

### 4.1 Technology Responsibilities

**NTM — Fleet Orchestration**

- Spawn the agent pool.
- Assign ready Beads to available agents.
- Monitor execution and agent availability.
- Coordinate dependency-driven task distribution.

**OMP — Agent Execution**

- Provide the execution runtime.
- Invoke specialist roles through subagents.
- Delegate task-specific work.
- Return execution results to the coordinating agent.

**Beads — Task and Workflow State**

- Maintain the Epic and individual tasks.
- Represent task dependencies.
- Track assignment and lifecycle state.
- Identify tasks eligible for execution.

**Markdown — Execution Evidence**

- Maintain a shared workflow tracker.
- Maintain individual Bead progression journals.
- Record findings, decisions and completion evidence.

## 5. Initial Agent Role Model

The initial experiment uses a common role and three specialist roles.

| Role | Responsibility | Invocation |
|---|---|---|
| Riker | Common coordination, delegation, verification and Bead lifecycle management. | Available in every NTM-spawned agent's OMP context. |
| Brent | Initial problem analysis and creation of the downstream execution Beads. | Initial Seed Bead only. |
| La Forge | Research and execution of the first two dependent Beads. | Beads 1 and 2. |
| Picard | Final synthesis, recommendation and preparation for human approval. | Final Bead only. |

The specialist roles are provisional experimental identities and may be revised as the architecture evolves.

### Role boundaries

- Riker is the common operating role, not a task-specific execution specialist.
- Brent is responsible for decomposing the initial request into exactly three dependent execution Beads.
- La Forge executes the first two Beads and provides evidence for verification.
- Picard completes the final synthesis but cannot authorize its own human approval.
- Human approval remains an explicit control boundary.

## 6. Initial Workflow Experiment

The first experiment evaluates a miniature sequential workflow.

**Example problem:**

Evaluate whether a self-hosted AI support assistant is suitable for handling internal IT support requests, considering capability, infrastructure, security, operational complexity and cost.

### Workflow sequence

| Stage | Role | Activity | Approval |
|---|---|---|---|
| Seed Bead | Brent | Analyze the request and create three dependent Beads. | Automatic after validation |
| Bead 1 | La Forge | Technology discovery and research. | Automatic after verification |
| Bead 2 | La Forge | Feasibility assessment. | Automatic after verification |
| Bead 3 | Picard | Final synthesis and recommendation. | Human approval required |

Dependencies:

```text
Seed Bead
    |
    v
Bead 1 — Technology Discovery
    |
    v
Bead 2 — Feasibility Assessment
    |
    v
Bead 3 — Final Recommendation
    |
    v
Human Approval
```

Automatic approval means that the coordinating Riker agent verifies the acceptance criteria and supporting evidence before closing the first two execution Beads.

The final Bead must remain open until an authorized human approves it.

## 7. Workflow Documentation

Every workflow experiment should maintain a common tracker and individual task journals.

Example structure:

```text
docs/
└── workflow-runs/
    └── <initiative>/
        ├── tracker.md
        └── journals/
            ├── <seed-bead-id>.md
            ├── <bead-1-id>.md
            ├── <bead-2-id>.md
            └── <bead-3-id>.md
```

**Tracker responsibilities**

- Overall workflow status.
- Current execution stage.
- Bead references and dependencies.
- Key findings and decisions.
- Approval status.
- Experiment outcome.

**Journal responsibilities**

- Assigned task and objective.
- Execution progress.
- Agent and subagent activity.
- Evidence and artifacts produced.
- Verification results.
- Blockers and completion status.

Beads remain the authoritative source of task state. Markdown documents provide readable execution history and evidence.

## 8. Experimentation Principles

StarfleetRecon follows these principles:

1. **Start small:** Begin with simple tasks before increasing fleet size or workflow complexity.
2. **Separate responsibilities:** Distinguish orchestration, coordination, planning and execution.
3. **Delegate execution:** Substantive task execution should happen through OMP subagents where specified by the experiment.
4. **Make dependencies explicit:** Use Beads rather than relying exclusively on agent instructions to enforce execution order.
5. **Verify before closure:** Completion reports must be supported by actual deliverables and acceptance criteria.
6. **Preserve human authority:** Autonomous execution must not bypass designated approval gates.
7. **Measure actual behavior:** Distinguish reported agent status from verified task completion.
8. **Maintain traceability:** Record execution evidence and architectural decisions.
9. **Design for recovery:** Account for interrupted agents, stalled tasks and incomplete assignments.
10. **Do not assume production readiness:** Experimental success does not automatically establish production suitability.

## 9. Experiment Lifecycle

Every experiment should follow a repeatable process:

```text
Define Experiment
       |
       v
Create Mission / Epic
       |
       v
Execute Workflow
       |
       v
Collect Runtime Evidence
       |
       v
Evaluate Results
       |
       v
Document Findings
       |
       v
Update Architecture / Decisions
       |
       v
Plan Next Experiment
```

Each experiment should identify:

- Objective and hypothesis.
- Initial conditions and configuration.
- Agent count and roles.
- Workflow type.
- Execution sequence.
- Expected behavior.
- Actual behavior.
- Failures and anomalies.
- Measurements and evidence.
- Conclusions and follow-up experiments.

## 10. Future Exploration

Potential future areas include:

- Dynamic agent spawning and retirement.
- Intelligent workload distribution.
- Context-aware agent cycling.
- Parallel execution of independent Beads.
- Multi-level OMP delegation.
- Automated completion detection.
- Script-assisted human verification.
- Agent communication through MCP Agent Mail.
- Persistent agent memory and recovery.
- Local LLM model selection and routing.
- Cost, latency and token consumption analysis.
- Isolated execution environments using Coder, OrbStack and Dev Containers.
- Specification-driven workflows using OpenSpec.

These are exploration candidates, not approved implementation commitments.

## 11. Project Status

**Current phase:** Initial architecture exploration.

**Initial mission:** Validate a small, sequential, human-supervised agent workflow.

**Primary question:**

Can a small AI agent fleet reliably coordinate, delegate, execute and complete a multi-stage task using explicit dependencies and mixed automatic/manual approval controls?

The answer must come from observed execution, not architectural assumptions.

---

**StarfleetRecon**

*Explore the fleet. Understand its behavior. Build on evidence.*
