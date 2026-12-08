# ADAPTIVE TEAM COMPOSITION

**Given a task: who should collaborate, how many should be involved, and how should they be connected?**

Project 7 of the QUENNE agent-economy series — the assembly layer. CKC ("finds and manages the right agents for tasks") appears in the MIT Media Lab cohort alongside the reputation and memory projects but without a public paper, so this build synthesizes the surrounding research into one coherent engine.

## The empirical case

- **The most complex adaptive system is not always the best.**
- A **single agent** beats a multi-agent team on a significant portion of ARC tasks.
- A **cognitively diverse static team** beats the most complex adaptive configuration on the hardest problems.

**Team composition is a contingency problem, not a "more agents is better" problem.**

## The four layers — Profile → Index → Compose → Adapt

| Layer | Question | Best-in-class reference |
|---|---|---|
| **Task Profiler** | What does this task actually require? | Semantic task parsing + CSP modeling; DyCo's cognitive role partitioning |
| **Agent Pool Index** | Who is available, at what cost, with what trust? | Marketplace registry (P1) + reputation (P2) + relationship state (P6) |
| **Composition Engine** | What team size, roles, and topology? | DyCo's dynamic teaming; MetaGen's query-conditioned role rewriting and constrained execution graph |
| **Runtime Router** | Should we add, swap, or stop? | DARC's defect-aware residual coverage; BiRouter's ImpScore/GapScore next-hop routing |

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Phases: [ROADMAP.md](ROADMAP.md)

## Where Adaptive Team Composition fits — the complete stack

| Layer | Project | Function | Composition's role |
|---|---|---|---|
| Commerce | Marketplace | Discovery, delegation, payment | Composition selects which discovered agents to hire |
| Trust | Reputation | Evidence-based scoring | Composition discounts low-trust candidates |
| Security | Collusion Detection | Multi-modal detection | Composition avoids known collusive pairs |
| Correctness | ExComm | Error control | Composition uses reliability signals to estimate team quality |
| Meta | Evaluation Science | Decides if it works | Composition's decisions are evaluated with CLEAR/pass^k |
| Continuity | Social Memory | Cross-session state | Composition uses relationship history for synergy estimates |
| **Assembly** | **Adaptive Team Composition** | **Who works together, and how** | **The stack stops assuming a fixed team** |

The previous six projects build the pieces of a trustworthy agent economy: agents, reputations, memories, and safeguards. This layer builds the **assembly logic** that turns those pieces into a working team for a specific task — conditioned on the task's actual demands, not on a static org chart.

## Status — honest frame

**Blueprint / synthesis stage.** No public CKC paper exists; this repository is an original synthesis of the surrounding research (DyCo, MetaGen, DARC, BiRouter, Teamknitt, the LLM Team Composition Paradox) into one engine design, with the four-layer architecture, the two-mode Composer, the 8-week roadmap, and the four hard problems. No code is running yet.

---

Created by Nick Santiago — Founder, QUENNE Initiative
Powered by Muse AI
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
