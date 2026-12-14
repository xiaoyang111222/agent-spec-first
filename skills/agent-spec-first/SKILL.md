---
name: agent-spec-first
description: Spec-first workflow for complex or ambiguous software builds — clarify requirements via structured interview into a spec file, validate core flows with throwaway prototypes before coding, build in small verifiable vertical slices, and restart cleanly when a build drifts. Use when starting a complex greenfield app, designing a large ambiguous feature, or restarting a derailed one-shot implementation. Do not use for small, well-defined tasks, routine bug fixes, or single-purpose scripts.
---

# Agent Spec-First

One-shotting a complex project from a spec — or worse, from a single prompt — usually ends in regret, even when the model can do it. This skill is the slower-looking workflow that actually finishes: spec through interview, prototype before code, build in pieces, and restart cleanly when the build diverges too far.

## When to use

- Starting a complex new project or a large, ambiguous feature.
- The user has an idea but the details (flows, edge cases, what "done" means) are not yet pinned down.
- A previous one-shot attempt drifted, and the right move is to restart with what was learned instead of patching.

Skip it for small, well-defined tasks. A bug fix or a script does not need a spec interview.

## The workflow

### 1. Interview to a spec

Do not start coding yet. If this is a feature in an existing codebase, inspect the relevant code and conventions first so you only ask about decisions the repo does not already answer.

Interview the user in short, focused rounds (2–4 questions per turn, proposing sensible defaults where possible):

- Core flows: who does what, in what order, and key failure/edge cases.
- Explicit non-goals: what is out of scope for v1. Naming non-goals early prevents the build from wandering.
- Verification criteria: what the user will click, run, or inspect to call it done.
- Open decisions: data model, auth, storage, integrations — get an answer or an explicit "you decide" for each.

Example: the user says "build me a habit tracker app." Do not scaffold. Ask: single user or accounts? Streaks computed how, and what breaks one? Reminders, and through what channel? Where does data live? What does the home screen show first? Ten minutes of this saves a rewrite.

**Exit criterion:** stop interviewing once core flows, non-goals, verification criteria, and all blocking decisions are settled (or delegated). Write the result to `SPEC.md` (covering Goals, Non-goals, Core Flows & Edge Cases, Key Decisions, and Acceptance Checks) and get explicit user confirmation before moving to Step 2.

### 2. Prototype the core flows before real code

For anything with a UI, build throwaway, zero-build interactive HTML mockups (plain HTML/CSS/JS, no bundler or install step) under a dedicated folder such as `docs/mockups/`.

- One self-contained HTML file per flow, or one file with switchable screens. Fake data, real clicks, including key empty and error states.
- Focus on layout, wording, step order, and visual hierarchy — not production styling or backend logic.
- Tell the user the exact file path to open, iterate until they explicitly approve the flows, and keep the approved files in `docs/mockups/` as reference only (not production source). Changing a mockup is minutes; changing the built thing is hours.

**No-UI projects (CLI, API, library, pipeline):** skip HTML mockups and prototype the contract instead — sample CLI transcripts, request/response payloads, or a tiny runnable stub the user can react to before full implementation.

### 3. Break the work down and build piece by piece

Before writing code, propose a short ordered build plan (typically 3–8 vertical slices) in dependency order, naming what each slice delivers and how it will be verified. Start once the user agrees on the plan.

- **Slice granularity:** each slice must deliver one end-to-end, observable capability (a rendered screen with fake data, a working endpoint, a passing CLI subcommand) — not an isolated horizontal layer like "all schemas" or "all utils."
- **Per-slice checkpoint:** implement the slice, verify it yourself (run tests, build, or exercise the flow), then show the user what landed and how to check it. Pause for user confirmation after foundational or high-risk slices, or whenever reality forces a spec change.
- Re-read the relevant sections of `SPEC.md` and the mockups before each slice so pieces stay aligned.

### 4. Iterate as needed

Expect the spec to be wrong in places. When reality disagrees with the spec, update the spec first, then the code — otherwise the next slice gets built against stale intent.

### 5. Restart cleanly when the build diverges too far

Propose a restart when you hit clear structural drift — for example:

- A core assumption (data model, state flow, or architecture) proved wrong and changes ripple across most files.
- Two or more patch rounds in a row still fail to converge or keep breaking earlier pieces.
- The user indicates the overall direction or UX no longer matches what they want.

Never delete or overwrite existing code unprompted. State plainly why restarting beats patching and ask the user to confirm. Once confirmed:

1. Preserve the old attempt safely (commit it or leave it on a separate branch, or start in a fresh branch/directory).
2. Update `SPEC.md` (and mockups if needed) with what was learned so the same mistakes are not repeated.
3. Restart from Step 3 using the updated spec and mockups, not the discarded code.

A restart with new information is progress, not failure. What to avoid is the slow patch spiral on a foundation nobody believes in anymore.

## Subagents and parallel work

Do not use subagents to decompose a single tightly coupled task — the main thread can plan its own work, and coordination overhead outweighs the benefit.

Use parallel subagents only for genuinely independent slices with clear interface contracts and non-overlapping file ownership (or isolated git worktrees/branches) — for example, implementing two independent screens or modules against the same approved `SPEC.md` and mockups, then integrating in the main thread.

## Rules of thumb

- No code before the spec interview is done and the spec is confirmed.
- No real implementation before core flows are prototyped (clickable HTML for UI work; concrete contract examples for non-UI work) and explicitly approved by the user.
- Small vertical slices, each verified and shown working. Never one giant silent build.
- The spec is a living file. Divergence updates the spec, then the code.
- Restarting is a legitimate move — proposed with reasons, confirmed by the user, old code preserved. Patching a diverged build forever is not.
