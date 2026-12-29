---
name: astack
description: Use when starting or resuming a coding task in a repository, when a change must be trusted without a full read, or when handing work to another agent. Covers features, bug fixes, refactors, and reviews.
---

# astack

## Goal

Make the smallest change that the repository can prove correct.

## The three rules

1. The codebase is the source of truth for current behavior. Run it, read it,
   trace it. A comment or README that describes current behavior is wrong until
   the code proves otherwise. A spec states intent, so a conflict between the
   spec and the code is a gap to report, not a fact to assume.
2. Every behavior claim ends with an executable check chosen from the 20-type
   matrix. A phase without one produces a guess.
3. A design pattern is an answer to a named smell. No smell, no pattern.

## Phase loop

Run the phases in order. Each phase has a gate. Open a gate with an artifact,
not a claim.

### 1. Frame

Restate the goal in one sentence. Name the observable behavior that changes and
who observes it. Find the smallest change that delivers it. List what you do not
know.

Gate: one-sentence goal and an explicit list of unknowns.

### 2. Recon

Load [codebase-truth](../codebase-truth/SKILL.md) and follow it.

Produce a truth table for every claim the change depends on:

| Claim | Evidence | Status |
| --- | --- | --- |
| Orders under 100 get 5% | `src/discount.js:4` | verified |
| Every order gets 10% | `README.md:12` | false, code gives 5% under 100 |

Run the existing test suite. Record the command and the result.

Gate: every claim cites `path:line` or a command, and the baseline suite has a
recorded result.

### 3. Contract

Load [test-confidence](../test-confidence/SKILL.md) and
[test-types](../test-types/SKILL.md) and follow them.

Write the check before the change.

- Bug: a reproduction that fails now.
- Feature: the smallest test of the new observable behavior.
- Refactor: the existing suite plus a characterization test for behavior it
  misses.

Select the applicable test types and record them in `TEST_PLAN.md`:

- Repo-level or multi-area change: write or update `TEST_PLAN.md` with all 20
  rows.
- One-file change: update the touched rows if `TEST_PLAN.md` already exists;
  otherwise record the applicable types and check commands in your report.

Gate: a check that fails for the expected reason, and a test plan that names a
command or a skip reason for every applicable type.

### 4. Design

Name the data shape before the code. Write down the types, the fields, the
states, and the boundary where external data is parsed.

If the change adds an abstraction or moves a module boundary, load
[design-patterns](../design-patterns/SKILL.md). Name the smell for an object
pattern or the forces for an architecture pattern. Record the choice, its cost,
and its test focus. If there is no smell and no force, write the smallest
function that works.

Gate: data shapes named, and either a pattern record or the sentence "no smell,
no new abstraction".

### 5. Build

Work in small steps. For each step:

1. Add one failing test.
2. Make it pass with the smallest change.
3. Refactor with the suite green.

Keep the diff inside the blast radius mapped in Recon. Do not fix unrelated bugs
in the same change. File them.

Gate: the suite is green after every step.

### 6. Verify

Run every check **after your final edit**. Any edit invalidates earlier runs.

1. Run every row marked `run` in `TEST_PLAN.md` (or in your Contract selection).
   Record each command and its summary line.
2. Run the full suite. Record the command and the summary line.
3. Run the real artifact the user will use. For a CLI, run the command. For an
   HTTP service, send a request. For a UI, drive the flow.
4. Read the diff. Check for debug output, commented-out code, unrelated edits,
   and comments or docs the change made false.
5. Report the exact commands and observed output. Never report a filtered,
   mocked, or skipped-assertion run as a full pass, and never extrapolate
   unprinted results.

Gate: every run row and the full suite have post-edit visible output.

## Other modes

### Resume

Inspect `git status`, `git diff`, and any existing `TEST_PLAN.md` or handoff
note. Re-run the last baseline or step test yourself instead of trusting prior
notes, then continue from the first unclosed gate.

### Review

Read the diff, then check all four evidence gates:

- Recon: every behavioral claim cites code or call sites, not comments or PR
  prose.
- Contract: bug fixes add a regression test; new behavior has tests through the
  public boundary with real assertions.
- Design: no speculative abstraction; module-boundary changes have a boundary
  test and recorded cost.
- Verify: post-edit commands and output are present, the real artifact was
  exercised, and no stale comments or debug code remain.

### Handoff

Leave a handoff note so the next agent does not guess or re-discover:

1. One-sentence goal and open unknowns.
2. Truth table and blast radius (`path:line`).
3. Current gate and last run command with observed output.
4. Next concrete step and active stop conditions.

## Stop conditions

Stop and report when:

- The test suite cannot run.
- The request contradicts the current behavior and the correct behavior is not
  stated.
- The next step is irreversible and no one approved it.

If a phase cannot finish, say which artifact is missing. Do not continue on a
guess.

## Scope

Small task, one file, obvious test: run Frame, Contract, Build, Verify. Skip the
full Recon table and the Design gate with one line each. Update `TEST_PLAN.md`
only if it already exists; otherwise name the checked type and command in the
final report. Never skip Contract or Verify.
