---
name: arena
description: "Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

# Arena

Open a checklist/todo list with one entry per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching anything. Run Arena from Hub (which spawns isolated candidate workspaces via `create_workspace`); inside a single workspace without delegation, prototype 2–3 competing options sequentially in separate branches or directories.

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
3. Pick 2–3 runners across distinct model families enabled in AgentsInTheCloud Settings (keeping at least two runners). Spawn more for multiple design directions, and repeat one model when the work is generation-bound, not judgment-sensitive. Pick each worker's reasoning level per the Delegation (Hub Only) section of the **npmode** skill.
4. Give each candidate its own isolated workspace (`create_workspace`) and its own Git branch (pushed at completion with exact SHA, or a dedicated path under `/persistent/arena-<slug>/candidate-<n>/` when no repo branch applies), per the **separate-before-serializing-shared-state** principle skill.

## Phase B: Fan out

Spawn all N worker workspaces in parallel via `create_workspace` in one turn (each starting with `Read /home/agents-in-the-cloud/.npstack/live/skills/npmode/worker.md before anything else.`), giving each the task, base branch/SHA, its own branch or output path, and instructions to push/save the artifact plus a short rationale naming the alternatives it considered and what it rejected. Wait with `wait_for_workspaces`.

If a candidate produces no output, proceed with N-1 and note the dropout.

## Phase C: Cross-judge

After all Phase B candidates push their branches/artifacts, spawn one read-only judge workspace on a model from a **different vendor** than Hub's model (if only one vendor is enabled, note that the vendor check did not run). Pass it the candidate branch names/SHAs (or `/persistent` paths) and the rubric; while you read in Phase D, the judge scores each candidate by neutral label on each rubric criterion and recommends a base. Park finished candidate and judge workspaces with `park_workspace` once synthesis is complete.

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the cross-judge when Phase C ran one. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary or smaller API, per the Laziness Protocol.

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand, per the **redesign-from-first-principles** principle skill, so the result stays coherent under one mental model. Don't paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Verify the synthesized artifact like any other output, per the **prove-it-works** principle skill. If verification finds a problem the arena missed, either Phase A was wrong (re-frame and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Don't paper over it.

## Outputs

One synthesized artifact, with a short synthesis note alongside naming the base and why, the cross-judge's verdict or that Phase C skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.
