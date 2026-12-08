# ARCHITECTURE — Profile → Index → Compose → Adapt

## Layer 1 — Task Profiler (capability signature, not just keywords)

A task cannot be routed by keyword matching. It must be parsed into a structured **capability signature** the composition engine can optimize against.

**Core dimensions of the signature:**

- **Required capabilities** — what skills must be present (e.g., code generation, retrieval, verification).
- **Uncertainty profile** — well-specified or open-ended? Exploration, or procedural execution?
- **Verification demand** — does the answer need independent checking, or is self-verification sufficient?
- **Decomposability** — splittable into independent subtasks, or inherently sequential?

**Reference approach:** the semantic-driven framework uses Qwen2.5-7B-Instruct for semantic task parsing and dynamic subtask allocation, then models team formation as a **Constraint Satisfaction Problem (CSP)** with elastic structures — from a single agent to a collaborative group. **DyCo** adds **cognitive role partitioning**: roles are not fixed job titles but cognitive functions (explorer, verifier, synthesizer) assigned from the task's uncertainty profile.

**Build task:** a `TaskProfiler` outputting a typed `CapabilitySignature`. LLM-based parser for semantic extraction, grounded with explicit constraint checks (e.g., "if the task requires code execution, at least one agent must have tool access").

## Layer 2 — Agent Pool Index (trust-aware candidate set)

The composition engine must not search a flat list. It searches a **trust-weighted, cost-annotated capability index**. Each candidate entry carries:

- **Capability vector** — what the agent has *demonstrably done* (from passport evidence, Project 2), not just what it claims.
- **Cost profile** — per-call cost, expected latency, token budget.
- **Trust score** — global reputation (Project 2) **plus** pairwise relationship state (Project 6): a high-reputation agent with a poor history with the requester is discounted.
- **Topology affinity** — whether this agent performs better in centralized, hierarchical, or debate-style configurations. **Teamknitt** explicitly binds an expertise directory and supports fourteen deterministic routing topologies plus custom directed graphs.

**Design principle (geometry of dialogue):** models that appear similar on benchmarks may be synergistic or redundant in a team. The index stores **pairwise synergy estimates** — learned from past joint runs — not just individual scores.

**Build task:** the index as a queryable service. On every composition request it returns a ranked shortlist under budget and trust constraints. **Log which candidates were excluded and why** — an evidence artifact for the evaluation layer (Project 5).

## Layer 3 — Composition Engine (size, roles, topology)

The core contribution. The engine chooses **team size, role assignment, and interaction topology jointly**, under cost and trust constraints.

**Reference architecture: DyCo-style dynamic teaming.** DyCo combines cognitive role partitioning, dynamic teaming, and **Exploration–Verification Alternation (EVA)** to balance idea generation with validation. On DeepResearch Bench, a diverse DyCo configuration reaches a **RACE score of 42.75**, outperforming the strongest multi-agent baseline by **4.6%** — and a budget-matched non-MBTI control confirms the gain is not explained by extra computation. **DyCo-Efficient** removes dynamic teaming and preserves most of the quality at roughly **one-thirteenth of the token cost** — a reminder that dynamic composition is a budget-tiered choice, not an always-on default.

**Complementary primitive: MetaGen-style role rewriting.** MetaGen generates and rewrites query-conditioned role specifications at inference time, maintains a controllable dynamic role pool, and instantiates a **constrained execution graph** around a minimal backbone — iteratively updating role prompts and structural decisions from lightweight feedback signals, improving the accuracy–cost trade-off over strong multi-agent baselines on code generation and multi-step reasoning.

**The contingency constraint (do not skip).** The **LLM Team Composition Paradox**: diversity is not universally beneficial. A homogeneous team of "Implementer" agents uniquely solves high-precision procedural tasks, while the hardest "Cognitive Labyrinth" problems are solved by a cognitively diverse team. The engine must output a **diversity target conditioned on task type** — not a fixed "always diverse" policy.

**Build task:** a Composer with two modes:

1. **Cheap mode** — greedy capability matching + trust-weighted cost minimization. For well-specified procedural tasks.
2. **Rich mode** — DyCo/MetaGen-style role rewriting + CSP-constrained topology instantiation. Activated only when the task profile signals high uncertainty or verification demand.

Mode selection is learned or heuristically gated by the Task Profiler — **not left to the user**.

## Layer 4 — Runtime Router (when to add, swap, or stop)

Static composition is insufficient; the team's needs change as the task unfolds. The runtime router decides whether the current team is still justified.

**Reference: DARC (Defect-Aware Residual Coverage).** DARC explicitly identifies which reasoning defects remain unresolved and decides whether the current multi-agent trajectory still justifies another agent call, routing among models or collaboration modes using learned routing parameters rather than a fixed protocol. The right primitive for the add/stop decision: if residual defect coverage is sufficient, stop; if a specific defect type remains uncovered, route to an agent with that capability.

**Reference: BiRouter (local next-hop routing).** Each agent autonomously executes "next-hop" task routing at runtime using only local information, scoring candidates by **ImpScore** (long-term importance to the overall goal) and **GapScore** (contextual continuity for the current task state). For when the central composer should not micromanage every handoff — agents self-organize within the topology the composer instantiated.

**Design rule:** the runtime router produces an **auditable trace** of every add/swap/stop decision — what defect was identified, which candidate was selected, and what the expected marginal improvement was. Without this trace, team composition cannot be debugged.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
