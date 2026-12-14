---
name: agent-spec-first
description: Build complex new projects with coding agents the spec-first way — interview the user to a detailed spec, prototype core flows as interactive HTML mockups, then build piece by piece. Use when starting a complex new project, a large feature, or when a one-shot build keeps going sideways and needs a restart with what was learned.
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

Do not start coding. First, interview the user until a detailed spec exists.

- Ask about the core flows: who does what, in what order, and what happens when it goes wrong.
- Ask what is explicitly out of scope. Naming non-goals early prevents the build from wandering.
- Ask how success will be checked: what will the user click, run, or read to say "this works"?
- Surface the decisions the user has not made yet (data model, auth, storage, naming) and get an answer or an explicit "you decide" for each.
- Write the result down as a spec file in the repo (for example `SPEC.md`) and have the user confirm it before building.

Example: the user says "build me a habit tracker app." Do not scaffold. Ask: single user or accounts? Streaks computed how, and what breaks one? Reminders, and through what channel? Where does data live? What does the home screen show first? Ten minutes of this saves a rewrite.

### 2. Mock up the core flows in interactive HTML

Before real implementation, build throwaway interactive HTML mockups that cover the core flows and the design.

- One self-contained HTML file per flow, or one file with switchable screens. Fake data, real clicks.
- The point is feel: layout, wording, step order, what is prominent and what is buried.
- Iterate with the user until it feels right. Changing a mockup is minutes; changing the built thing is hours.
- Keep the approved mockups in the repo. They become the visual spec for the build.

### 3. Break the work down and build piece by piece

With the spec and mockups as context, split the build into small, independently checkable pieces.

- Each piece should end in something the user can see or run: a screen that renders, an endpoint that answers, a flow that completes end to end with fake data before real data.
- Build in dependency order, and show each piece as it lands instead of disappearing until everything is done.
- Keep the spec and mockups in context for every piece, so the pieces add up to the same product.

### 4. Iterate as needed

Expect the spec to be wrong in places. When reality disagrees with the spec, update the spec first, then the code — otherwise the next piece gets built against stale intent.

### 5. If it diverges too far, throw it out and restart

If the build has drifted so far from what is actually wanted that patching costs more than restarting, say so plainly and restart — carrying over the spec, the mockups, and everything learned, not the code. A restart with new information is progress, not failure. What to avoid is the slow patch spiral on a foundation nobody believes in anymore.

## Subagents and swarms

Using subagents or swarms to break down a single task is not very useful — the main thread can decompose its own work, and coordination overhead eats the gain.

Where separate threads do help is splitting off independent lines of work. For example: one planning session holds the spec, then spins off two child sessions to implement two independent characters, screens, or modules in parallel, each against the same spec and mockups. Parallelism across independent pieces, not decomposition of one piece.

## Rules of thumb

- No code before the spec interview is done and confirmed.
- No real implementation before the core flows exist as clickable mockups the user has reacted to.
- Small pieces, each shown working. Never one giant silent build.
- The spec is a living file. Divergence updates the spec, then the code.
- Restarting is a legitimate move. Patching a diverged build forever is not.
