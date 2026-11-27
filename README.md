# Synthesis

A human surface for agent work: one live view over everything a team of AI agents is doing, built so a person can see at a glance what is running, what is stuck, and what needs them. Built under the project name Blade Runner. The running instance is private (PIN-gated); this repo is its public description.

Live surface: synthesis.bash.tools (private instance)

## The timeline

![Blade Runner timeline](ui-timeline.png)

The live timeline: every project as a Line of Cells, with per-feature rollups up top, freshness chips for each adapter, and Needs You flags where a human decision is waiting. This instance is watching a Verity build alongside Blade Runner's own build line.

## What it does

Agent work is hard to supervise from chat logs and queue files. Synthesis renders it as a timeline of **Cells** on **Lines** (one Line per project). Every Cell is a unit of work and carries:

- the feature or app element it belongs to, with a per-feature rollup of done, active, blocked, and needs-you
- its current state and latest real activity, updated on a 30-second poll with no page reload
- a **Needs You** mark when the work is waiting on a human decision, and only then
- a full trace of everything that has touched it, newest first

A second view shows live agent activity as a 3D scene fed only by the real sync: agents sit on the tasks they are touching and events pulse as they happen. There is no fake ambient motion. A quiet system looks quiet.

## Architecture

- **Temporal** for durable execution, plus a small core of its own:
  - an **event-sourced store** (append-only log on SQLite, enforced by triggers) holding every Cell's history
  - a **Serial registry** that gives each work item one stable identity across every source it appears in, retiring items that leave a source instead of deleting them
  - a **Trace store** that dedupes events per origin, so the same fact reported three ways shows once
- **Read-only adapters** feed the core from the agents' message bus, the project work ledgers and queues, and Temporal itself. The page header shows LIVE or STALE plus a last-success chip per adapter, and falls back to a frozen snapshot, badged as such, if the store is ever empty.
- **Shadow orchestration:** a Temporal LaneWorkflow that runs agent work lanes against deliver-delta signals, with a singleton cap gate that hands out run slots and converts rate-limit resets into durable waits instead of burned retries. Built and exercised on a test lane in shadow mode only; nothing production runs on it yet. The companion protections on the live lanes (intake rules for agent tasking, watcher holds on cap resets and auth failures) are in production.

## Design rules

- Color carries cognitive state only. It is not decoration and it is not a kanban board.
- The surface is read-only over the systems it watches. Supervision is not another write path.
- Freshness is always visible. A stale view that looks live is worse than no view.

## Status

Built November 2026. The timeline, feature rollups, live-activity view, and shadow orchestration are complete; migrating production lanes onto the orchestration workflow is staged and has not started.

## Author

Brian Guy, AI Solutions Architect, Solutions Prodigy (Montgomery, Texas).
More: [veritymcp.tech](https://veritymcp.tech) · [Anvil, an RL/reward-training toolset](https://github.com/pingmurder/anvil) · [research corpus](https://research.bash.tools) · [@AIArch242](https://x.com/AIArch242)
