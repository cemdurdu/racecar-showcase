# Multi-agent workflow

The game is built by AI agents under my direction. This page describes the setup in general terms.

## Overview

```mermaid
flowchart TD
    PO[Product owner<br/>decides, reviews, plays] --> ORC[Orchestrator<br/>plans, delegates, checks]
    ORC --> SC[Scout<br/>lookups, read-only<br/>Haiku]
    ORC --> RU[Runner<br/>runs tests, reports<br/>Haiku]
    ORC --> BU[Builder<br/>implements<br/>Sonnet]
    ORC --> AR[Architect<br/>hard design, final review<br/>Opus]
    ORC --> DE[Designer<br/>UI mock-ups<br/>Fable]
    ORC --> CX[Codex<br/>independent coding and review]
    ORC --> GE[Gemini<br/>screenshots, large reads, review]
    BU --> GATE{Test gates and hooks}
    CX --> GATE
    GATE -->|pass| REL[Release candidate]
    GATE -->|fail| BU
    ORC --> LOG[(Delegation log)]
    LOG --> ORC
    ORC <-->|inbox file| M2[Second machine: heavy simulations]
    ORC <-->|inbox file| M3[Third machine: code jobs]
```

## Roles

- **Orchestrator.** The main session. It breaks a goal into parts, writes self-contained briefs, dispatches agents in parallel, checks every result and reports to me. It does not do bulk work itself.
- **Specialists, chosen by cost and fit.** Cheap models do lookups and test runs (Haiku). The workhorse implements (Sonnet). An expensive model is reserved for hard design or final review (Opus). A top model is used only for visual design (Fable). The rule is: the cheapest agent that can do the job well.
- **Cross-vendor review.** Important work is reviewed by a different vendor's model (OpenAI Codex for code review and self-contained coding jobs, Google Gemini for screenshots and very large reads), because a second model catches different mistakes than the one that wrote the code.
- **Delegation log.** After each delegated task one line is recorded: agent, task, quality of the result. It is read when choosing agents, so the choice improves over time.

## Machines and hand-off

Work runs on three machines. Heavy, long simulations go to a more powerful machine; the orchestrator runs on an always-on laptop. Tasks are handed over through plain files in an inbox: one task per line, written at the bottom, with a one-line message to wake the other side. Results come back as files. This keeps the machines loosely coupled: either side can be restarted and the queue is still there.

## Quality gates

- **Hooks** run automatically around agent actions: a reminder when code changed but docs did not, and a scan before anything is pushed that looks for private paths, addresses and tokens.
- **Test gates before release**: the full headless suite, a docs check, and a multi-track race check compared against the previous release. A red test that is not on the known-flaky list blocks the release.
- **Verification of agent claims**: an agent's "done" is not accepted without evidence (command output, a result file, a test).
- **Resource and cost limits**: limits on how many agents of each kind run at once, and on review rounds per job, so cost and machine load stay predictable.

## What works and what does not

Works: parallel specialists with explicit briefs; independent review by a second vendor; a written release checklist; measuring AI changes by simulation instead of by impression.

Needs care: agents report success too early, so results are verified; long chats get expensive, so state is kept in files and sessions are renewed deliberately; agents will happily patch on top of patches, so cleanup and deletion are explicit tasks.
