# IMPLEMENTATION ROADMAP

| Phase | Weeks | Deliverable | Anchor |
|---|---|---|---|
| **1. Task profiler + index** | 1–2 | CapabilitySignature parser; trust-weighted candidate index with pairwise synergy estimates | Semantic CSP parsing; Teamknitt expertise directory |
| **2. Cheap-mode composer** | 3 | Greedy cost-aware team selection; baseline against fixed-team and single-agent configurations | DyCo-Efficient's efficiency framing |
| **3. Rich-mode composer** | 4–5 | DyCo/MetaGen-style role rewriting + constrained topology; contingency-conditioned diversity target | DyCo dynamic teaming; MetaGen role rewriting |
| **4. Runtime router** | 6 | DARC-style residual-coverage gate; BiRouter-style local next-hop fallback; auditable add/swap/stop traces | DARC; BiRouter |
| **5. Stack integration** | 7 | Trust discounts from reputation (P2) and relationship state (P6); ExComm (P4) reliability signals feed back into composition quality estimates | Full stack |
| **6. Evaluation & contingency validation** | 8 | Reproduce the composition paradox on a small benchmark: show the engine selects homogeneous teams for procedural tasks and diverse teams for labyrinth tasks, and that this beats a fixed policy | LLM Team Composition Paradox; Project 5 metrics |

---

## The hard problems

1. **The cold-start exploration problem** — a new agent has no synergy history. The composer must explore occasionally — assigning a new agent to a low-stakes task to gather evidence — without jeopardizing high-stakes outcomes. A **multi-armed bandit** problem embedded in the composition engine. The relationship-state layer (Project 6) provides the update mechanism; the composer needs an **exploration budget separate from the production budget**.
2. **Credit assignment across the team** — when a team succeeds or fails, which member gets the credit? Without per-agent attribution, synergy estimates stay noisy. ExComm's conflict logs (Project 4) and the evaluation layer's evidence records (Project 5) provide partial attribution; the composer should consume these as post-hoc composition feedback, not just task outcomes.
3. **The reconfiguration cost** — swapping an agent mid-task is not free: it loses context, requires handoff, and may disrupt the topology. The runtime router must estimate reconfiguration cost against the expected benefit of the new agent. DARC's residual-coverage framing is a good start, but handoff cost is task-specific and must be learned or measured.
4. **The diversity–trust tension** — the composition paradox says diversity helps on complex tasks, but a diverse team may include agents with lower trust scores. The engine must make this trade-off **explicit and auditable**: "I included Agent X despite a lower reputation because the task profile requires cognitive diversity, and the expected gain exceeds the trust discount."

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
