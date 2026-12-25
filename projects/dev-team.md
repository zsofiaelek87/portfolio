# Dev Team

**Stack:** TypeScript

<!-- Entries below are drafted from private repositories by the portfolio agent
     and published only after review. Source code is not public. -->

<!-- portfolio:overview -->

> Routes rough ideas through a gated PM workflow to reviewed GitHub PRs

## What it is

Turning a vague idea into a merged pull request normally requires sustained focus across scoping, planning, and execution—context that is easy to lose. This orchestrator handles that pipeline semi-autonomously: a PM Gatekeeper hardens a rough input into a testable specification before any code runs, and every output lands as a reviewable GitHub PR. It is built for a solo operator who wants to stay in control of merges while offloading the mechanical work in between.

## How it works

1. An operator submits a raw idea or nontechnical report through the Next.js dashboard.
2. The PM Gatekeeper separates evidence from unknowns, asks only answerable clarification questions, and produces a structured specification.
3. The plan passes a requirements gate and a plan gate before any execution begins.
4. A fresh Codex session plans the work; bounded Codex sessions execute it through a model ladder, with paid API as an explicit capacity-only fallback.
5. The worker runs the approved plan inside a hardened executor sandbox on an Ubuntu VM, with no orchestrator secrets exposed inside.
6. Output is committed to a dedicated branch and opened as a GitHub PR, with automatic merge available behind the AUTO_MERGE_PRS flag.

## What makes it interesting

- Hardened executor sandbox (D1): orchestrator secrets are explicitly excluded from the execution environment.
- Hard per-task ceilings on wall-clock time, turns, and tokens (D3) prevent runaway jobs; cost figures are display-only estimates, never enforcement targets.
- Hybrid subscription-first model routing: a strong fresh session plans, bounded sessions execute down a model ladder, and paid API fallback is a last-resort capacity policy—not the default.
- Spec Assist gating: the Gatekeeper must resolve unknowns and produce a testable specification before the plan gate opens, so no Codex context starts from an ambiguous brief.
- Semi-autonomous by design (D4): PR merge always requires operator approval, with auto-merge opt-in rather than opt-out.

## Stack

TypeScript · Next.js · Node.js · Firebase · Firestore · Firebase Authentication · GitHub Apps · Anthropic · pnpm · Ubuntu

<!-- /portfolio:overview -->

## Recently shipped

<!-- portfolio-entry:dev-team/commit/b9004b1 -->
### A day planner that protects building time

Backlog items waiting on a single person have a habit of piling up invisibly — present on the list, absent from the day. This commit gives the day planner a scheduling pass that looks at everything blocked on her and books the highest-priority items into three real calendar slots, rather than leaving the selection to willpower or memory.

Three slots is a deliberate constraint, not a default. It keeps the day from becoming a triage exercise and leaves room for the work that does not arrive pre-labelled.

- Automatically selects and schedules work that is waiting on one person
- Hard cap of three slots per day prevents overcommitment by design

<sub>TypeScript · GitHub</sub>
<!-- /portfolio-entry:dev-team/commit/b9004b1 -->
