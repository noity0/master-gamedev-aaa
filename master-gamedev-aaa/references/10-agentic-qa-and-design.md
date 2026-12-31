# Agentic GameDev QA, Invariants, Tuning & Mini-Game Design

Total bundled skills: **37**


## Index

- **`adversarially-validating-game-repairs`** (agentic-gamedev-skills-main): Stress-tests an already-written game bug fix with adversarial cases selected from the state, timing, identity, lifecycle, persistence, and input surfaces the patch can actually rea...
- **`arcadifying-mini-games`** (agentic-gamedev-skills-main): Converts a working mini-game into a complete arcade game by adding round structure, ceremony screens (READY / round clear / death / game over), a score economy (extends, round bonu...
- **`auditing-game-screen-readability`** (agentic-gamedev-skills-main): Audits captured frames of a running game at key moments for text and indicators that are overlapped, clipped, faint, small, too brief, unexplained, or unnecessary. Use when a game ...
- **`auditing-gameplay-implementation-coverage`** (agentic-gamedev-skills-main): Audits a stateful game's spec, implementation, presentation, and tests for missing members of behavior families, such as a phase lacking an input alias, an actor skipping a rule, a...
- **`building-era-authentic-game-audio`** (agentic-gamedev-skills-main): Designs, implements, and validates a complete game-specific procedural audio system inspired by late-1970s to mid-1980s arcade and console hardware, including BGM loops, adaptive c...
- **`creating-godot-procedural-audio`** (agentic-gamedev-skills-main): Designs and implements procedural audio for Godot games. Use when creating runtime SFX with Godot built-in audio APIs, mapping game events to timbre, or avoiding external audio ass...
- **`critiquing-own-response`** (agentic-gamedev-skills-main): Reviews the agent's own immediately preceding response as an advisory pass, surfacing assumptions, reasoning gaps, alternatives, and unverified claims. Use ONLY when the user expli...
- **`curating-game-concept-portfolio`** (agentic-gamedev-skills-main): Curates a supplied set of game ideas into a small mechanically diverse portfolio by normalizing prose into mechanism signatures, clustering structural duplicates, excluding demonst...
- **`designing-mini-games`** (agentic-gamedev-skills-main): Designs original, compact mini-games — rules, controls, scoring, hazards, and difficulty curves — for any input scheme, including one-button (tap / hold / release) games. Use when ...
- **`designing-minimal-game-rules`** (agentic-gamedev-skills-main): Turns an abstract game-design seed into a minimal discrete-state rule system by generating conflict-axis candidates, stress-testing with Rule Breaker and Strategy Breaker roles, th...
- **`designing-retro-arcade-sound-kits`** (agentic-gamedev-skills-main): Designs and validates event-driven retro-arcade sound kits (SFX + jingles) where game code emits abstract event names and an adapter/synth layer maps and plays them. Use when autho...
- **`developing-with-crisp-game-lib`** (agentic-gamedev-skills-main): Creates or repairs browser mini-games specifically using crisp-game-lib. Use only when the user explicitly asks for crisp-game-lib or the existing project already uses it; skip for...
- **`directing-game-visuals`** (agentic-gamedev-skills-main): Directs readable, coherent game visuals. Use when defining visual hierarchy, palette roles, screen composition, event feedback, or reducing generic AI-looking game art without rely...
- **`dispatching-agent-work`** (agentic-gamedev-skills-main): Routes a user's request to a separate task, subagent, automation, or current agent with an appropriate model role, reasoning effort, and workspace isolation. Use when the user or a...
- **`evaluating-gameplay-balance`** (agentic-gamedev-skills-main): Evaluates and improves gameplay balance from telemetry in any engine. Use when comparing monotonous vs exploratory play, diagnosing death/spawn/scoring/input issues, setting diffic...
- **`exploring-game-design-space`** (agentic-gamedev-skills-main): Explores a broad game-design space by generating structurally varied concepts, attacking obvious failures, mutating promising mechanisms, and returning a small set of distinct test...
- **`extracting-agent-skills`** (agentic-gamedev-skills-main): Distills reusable agent procedures, validation loops, debugging methods, tool-use patterns, and decision rules from completed, paused, abandoned, or failed projects. Use when closi...
- **`extracting-spec-design-ladders`** (agentic-gamedev-skills-main): Reverse-engineers existing source code into a two-layer artifact ladder — a concrete reproduction spec (preserves behavior-affecting constants, same-tick ordering, input edges, col...
- **`gating-by-blind-restoration`** (agentic-gamedev-skills-main): Validates that one abstraction layer (a spec, design doc, schema, contract, or generated artifact) is self-sufficient by spawning an ISOLATED sub-agent that sees only that layer an...
- **`gating-expensive-batch-work`** (agentic-gamedev-skills-main): Splits a batch of expensive per-item agent work into a cheap reversible pass over every item and an expensive irreversible pass, separated by a method-freeze checkpoint. Use when r...
- **`gating-intent-legibility`** (agentic-gamedev-skills-main): Measures whether a player who was never told the rules can read a game's intent off the screen, by sampling scenes from a recorded run and having an isolated agent that has not see...
- **`generating-dot-assets`** (agentic-gamedev-skills-main): Generates transparent pixel-art object assets from a subject and target pixel size using a host-provided image-generation tool, chroma-key removal, pixelization, exact canvas fitti...
- **`generating-retro-arcade-concepts`** (agentic-gamedev-skills-main): Batch-generates, evaluates, and specs multiple fixed-screen arcade game concepts in the style of 1978-1985 cabinets (default profile: 1980-1983). Use for a concept slate or for tur...
- **`generating-semantic-game-mutants`** (agentic-gamedev-skills-main): Injects controlled semantic defects (such as timing, scoring, persistence, or RNG) into a game or its trace reducer, with a withheld manifest and clean controls. Use when measuring...
- **`implementing-gameplay-invariants`** (agentic-gamedev-skills-main): Translates game design prose into engine-neutral implementation invariants and validation checks. Use when implementing or reviewing game mechanics where idle, hold-only, mashing, ...
- **`localizing-game-state-divergence`** (agentic-gamedev-skills-main): Localizes a reproducible gameplay defect to the first tick at which game state violates an invariant, by replaying a deterministic repro case and scanning a per-event observation t...
- **`maximizing-game-feel`** (agentic-gamedev-skills-main): Improves the tactile satisfaction (\"game feel\") of action games whose visuals are functional but flat. Use when a game runs correctly but feels lifeless; applies to players, enem...
- **`migrating-agents-md-to-control-flow`** (agentic-gamedev-skills-main): Audits repositories that rely heavily on AGENTS.md, CLAUDE.md, copilot instructions, or similar agent instruction files, then migrates repeatable workflows into skills, mandatory c...
- **`probing-web-game-mechanics`** (agentic-gamedev-skills-main): Verifies that implemented game mechanics match their spec by injecting game state into a live headless browser and asserting the resulting transitions (phase changes, scoring formu...
- **`refining-game-prototypes`** (agentic-gamedev-skills-main): Drives a playable game build through staged refinement of structure, difficulty, presentation, and cleanup, choosing and verifying one fix at a time without waiting for a reviewer....
- **`refining-workflows-from-artifacts`** (agentic-gamedev-skills-main): Refines a reusable agent workflow based on an actual execution result, review, failure, or simulation output. Classifies problem causes (task/execution/workflow/evaluation/capabili...
- **`running-headless-godot`** (agentic-gamedev-skills-main): Runs reproducible headless Godot 4.2+ workflows for CLI commands, exports, scripted scene edits, and tests. Use when running Godot CLI commands, editing .tscn via script, capturing...
- **`scaffolding-godot-mini-games`** (agentic-gamedev-skills-main): Scaffolds a minimal Godot mini-game project from a reusable infrastructure-only template. Use when starting a Godot 4.2+ mini-game that needs headless tests, Web export defaults, c...
- **`smoke-testing-web-games`** (agentic-gamedev-skills-main): Smoke-tests a browser game build in a headless browser through load, idle, and input phases, failing on console errors, uncaught exceptions, or crashes. Use after changes that can ...
- **`stress-testing-game-concepts`** (agentic-gamedev-skills-main): Audits one or more game concepts, rule specs, or early prototypes adversarially for unreachable goals, dominant simple policies, agency collapse, irrelevant mechanics, reward explo...
- **`styling-web-game-typography`** (agentic-gamedev-skills-main): Implements readable, licensed typography for distributed games (web export, downloadable, packaged). Use when defining theme-based text roles, adopting fonts, handling font license...
- **`verifying-turn-based-games`** (agentic-gamedev-skills-main): Verifies two-player strict-alternating-turn games via a pure-function engine contract and bot-ladder / WP-tension metrics. Use when designing or implementing board/card games that ...


## Skill: `adversarially-validating-game-repairs`
*Source: agentic-gamedev-skills-main*

# Adversarially Validating Game Repairs

## Purpose

A fix that makes the symptom disappear has proven one thing: the symptom disappears under the one
condition that was tried. That is compatible with the fix being correct, and equally compatible with
it being a guard at the reader, a clamp on the output, a special case that happens to cover the
reported input, or a change that works only at 60 fps on seed 2001.

This procedure attacks the fix with conditions its author did not have in mind, and produces a
record an independent reader can check without re-deriving the author's reasoning.

## When to Use

- A patch exists, the reported symptom is gone, and confidence in *why* is low.
- The fix touches lifecycle, identity, timing, ordering, persistence, or a shared/pooled resource —
  the areas where a locally correct change is most often globally wrong.
- Before shipping a repair to a mechanic that players can grind, repeat, or abuse.

## When Not to Use

- No patch yet. There is nothing to attack.
- The build crashes or throws — establish runtime health first; adversarial conditions on a build
  that does not run produce noise.
- The question is whether a mechanic matches its written spec, or whether the game is well
  balanced. Both are different questions with different instruments.
- The change is cosmetic and cannot reach game state.

## Required Inputs

- The patch, as a diff.
- The `ReproCase` the patch was written against — minimal contract, inlined so this skill needs
  nothing else:

  ```yaml
  id:            # stable name for this defect
  seed:          # RNG seed, or "none"
  build:         # commit / build identifier
  setup:         # starting state or save slot
  inputs:        # ordered input events with tick indices — the input tape
  observe:       # the wrong observable, as a value
  expected:      # the healthy value
  determinism:   # always | intermittent(n/m runs)
  ```

- The invariant the patch claims to restore, stated as a checkable predicate.
- Whatever passing checks existed before the patch, so pass-to-pass has a baseline.

## Procedure

1. **Restate the claim without the author's explanation.** Write, from the diff alone, what the
   patch changes and what would have to be true for that to fix the reported symptom. Do not read
   the author's rationale first, and do not treat it as evidence when you do. An explanation is a
   hypothesis with a motive; the diff is the artifact.

2. **Establish fail-to-pass and relevant pass-to-pass.** Run the `ReproCase` on the pre-patch build (must
   fail) and the post-patch build (must pass). A repro that does not fail before the patch
   invalidates everything downstream — stop and fix the repro. Then run the existing healthy checks
   whose paths the patch can reach and confirm they still pass. State what those checks exercise;
   an unrelated green suite is not evidence. Record counts, not adjectives.

3. **Select adversarial cases by reachability and failure cost.** Use
   `references/adversarial-conditions.md` as a routing catalog, not a universal checklist. Map the
   diff and restored invariant to the state surfaces they can reach, then run the cheapest cases
   that cover those surfaces:
   - vary seeds only when the patched path consumes or depends on RNG;
   - vary frame/tick rate only when it reaches elapsed time, frame counts, deadlines, or ordering;
   - exercise pause/resume, scene transitions, or save/load only when it reaches that lifecycle;
   - exercise pooling, identity reuse, same-tick events, or deferred completions only when it
     reaches identity, ordering, or lifetime;
   - measure performance, memory, or build time only when a prior budget exists and the patch can
     affect it.

   Do not enumerate catalog rows the patch cannot reach. Record a reachable, high-cost condition in
   `untested_scope` when it matters but cannot be run.

4. **Attack the fix's shape, not only its inputs.** For each of these, decide yes/no with evidence:
   - Does the patch change the **first divergent write**, or add a check downstream of it? A guard
     at the reader leaves the bad write in place and fails the moment a second reader appears.
   - Does it **clamp an output** (`max(0, hp)`, `min(cap, score)`) rather than prevent the bad
     value? Clamping converts a visible defect into a silent one.
   - Does it **special-case the reported input** — a condition mentioning the exact entity, level,
     seed, or count from the bug report?
   - Does it change **only a constant** where the report describes wrong logic? Retuning a number is
     not a logic repair, and the two are routinely confused because both make the symptom go away.
   - Does it introduce state that a **pool, restore, or scene reload** can carry across a lifetime
     boundary?

5. **Test the inverse.** Construct a case where the patched code path *should not* trigger and
   confirm it does not. A fix that suppresses the symptom by suppressing the whole mechanic passes
   every test aimed at the bug.

6. **Judge by outcome, never by diff similarity.** If a reference or "correct" patch exists, do not
   compare against it. A different change that restores the invariant is correct; an identical
   change that does not is not.

7. **Do not let the fix's author supply the verdict.** The evidence must be reconstructable from the
   diff, the `ReproCase`, and the recorded runs alone. If a claim in the record can only be checked
   by asking the author what they meant, it is not evidence — rewrite it or drop it.

## Stop Conditions

- **The repro does not fail pre-patch.** Stop at step 2. Nothing after it means anything.
- **Any adversarial case reproduces the original symptom.** Stop and report; the patch is
  incomplete. Do not extend the patch and re-run in the same pass — a fix shaped around the case
  that caught it is a bigger overfit than the one you started with.
- **The invariant cannot be written as a predicate.** Report that the patch is unvalidatable by this
  method and say what a human has to judge instead.
- **Behavior is indistinguishable with and without the patch across every case.** Report
  `undecidable`. Do not resolve it by preferring the patched version.

## Output

A `PatchEvidence` record. Field list and a worked example are in `references/patch-evidence.md`;
the required fields are:

```yaml
patch_id:
root_cause_hypothesis:
violated_invariant:
fail_to_pass:
pass_to_pass:
adversarial_cases:
cross_configuration:
performance_impact:
fix_shape:
inverse_test:
untested_scope:
confidence:            # high | medium | low | undecidable
human_decisions_required:
```

`human_decisions_required` may not be empty. `untested_scope` contains important conditions the
patch plausibly reaches but this pass did not run; use `none identified from patch reachability`
when there are none. That phrase is scoped to the patch, not a claim of exhaustive game-state
coverage.

## Validation

- `fail_to_pass` names a run that actually failed before the patch.
- `pass_to_pass` reaches the patched subsystem, and an inverse case confirms the patched path does
  not fire when it should not.
- The restored invariant is evaluated directly on the post-patch repro.
- Every selected adversarial case names the patch surface that made it relevant.
- `confidence` is justified by the recorded runs and downgraded to `low` when `untested_scope`
  covers a condition the patch plausibly reaches.
- No field cites the author's explanation as its support.
- Steps 4 and 5 are answered explicitly, not implied by the other results.

## Common Failure Modes

- **Grading the explanation.** The rationale is coherent, so the patch is accepted. Coherent
  rationales accompany wrong patches at roughly the rate they accompany right ones.
- **Reporting the pre-existing suite as pass-to-pass.** A suite that never covered the mechanic
  passes before and after and proves nothing. Say what the passing checks actually reach.
- **Skipping a reached source of variation.** If the patched path consumes RNG, crosses a lifetime
  boundary, or depends on event timing, the corresponding condition is relevant even when the diff
  looks locally deterministic.
- **Confusing "symptom gone" with "invariant restored".** These come apart exactly when the patch
  is wrong, which is the case worth detecting.
- **Extending the patch mid-run.** Each extension invalidates the evidence collected so far, and the
  record ends up describing a patch that no longer exists.

## References

- `references/adversarial-conditions.md` — the condition catalog, with the setup and the observable
  break for each.
- `references/patch-evidence.md` — full `PatchEvidence` schema and a worked example.


## Skill: `arcadifying-mini-games`
*Source: agentic-gamedev-skills-main*

# Arcadifying Mini-Games

Add time structure, ceremony, score economy, recognition, and attract behavior around an existing real-time core loop. Implement only missing layers; do not redesign the core mechanic under this workflow.

## Entry gate

Confirm that a playable loop exists and is not known to be broken or unfun. Use existing runtime, play, or telemetry evidence when available. Missing prior evidence does not require a sweep of every game-verification skill; run only the smallest check needed before wrapping the loop, and report remaining uncertainty.

## Workflow

### 1. Inventory missing arcade layers

Check for rounds/waves, clear condition, READY/clear/death/game-over ceremony, extend economy, initials and persistent rankings, attract mode, progress HUD, and separated jingles/SEs. Preserve working layers and implement only the gaps.

### 2. Define round data before code

Create a data table rather than branching round logic. Use parameter mixes of existing pieces to create round personalities, include a deliberate breather after a hard stretch, and choose a clear quota in a stable in-world event rather than multiplier-inflated score. Read [arcade-system-details.md](references/arcade-system-details.md) before setting round counts, lap scaling, quotas, or time bonuses.

### 3. Install one phase machine

Use one `phase` variable as the source of truth:

```text
ready → play → clear → ready
             ↘ death → play
                       ↘ entry → table → game-over/title path
```

Preserve these invariants:

- Every update section and input handler checks the current phase.
- A transition re-checks phase before later same-frame spawners, collisions, or scoring run.
- Chained confirm-driven phases use a short grace period so one just-pressed edge cannot skip several screens.
- READY, clear, and death freezes stop input, spawning, collision, movement, timers, and cooldown mutation; drawing and ceremony scheduling may continue.
- Engine calls that stop the update loop happen only after custom entry/table phases and scheduled jingle work are complete.
- A round boundary removes every hazard together with its in-flight effects (blasts, shockwaves, queued shots), on clear and again at the next round's start; time frozen during a ceremony otherwise resumes them on the new round.
- A failure condition that accumulates (lost units, missed targets, a filling meter) does not advance while the player is dead or respawning, and state already beyond the player's reach at the moment of a miss is charged to that miss, not the next one.
- The final clear sets no next-round state: no respawn invulnerability, no READY, no pending spawns.

### 4. Add a coherent score economy

Define extends, round-clear bonuses, name entry, top-five persistence, default rankings, tie behavior, and non-qualifying-score behavior as one system. Read [arcade-system-details.md](references/arcade-system-details.md) before implementation; it contains thresholds, entry UI models, merge-at-read persistence, and replay-dependent qualification rules.

### 5. Separate ceremony audio

Map round start, clear, extend, and game over to jingles; map momentary actions to one-shot SEs. When the engine has no jingle API, process a frame-indexed note queue while the update loop is still active. Use `designing-retro-arcade-sound-kits` only when the game needs a full event-kit design, not merely to satisfy this link.

### 6. Build attract mode

Prefer an existing deterministic replay facility when it records the controls the game needs. Otherwise drive the real game through a policy interface that emits the same control record as human input. Read [arcade-system-details.md](references/arcade-system-details.md) for replay guards, keyboard limitations, scripted autopilot, and the optional naive policy used for fairness measurement.

Attract mode must not write rankings, stall indefinitely in entry screens, or diverge because of mutable/non-deterministic phase decisions.

## Validation

Scope checks to the layers changed, but validate the integrated cycle when the full wrapper changed.

- Inject or arrange state to test quota → clear → next round, extend crossing, entry save/skip, ranking ties, and any rule-changing round.
- Force ceremonies to coincide: an extend earned by the clear bonus itself, a miss on the frame of a clear, an extend during the death sequence. Each banner, counter change, and jingle must remain visible or audible; one overwriting another is the usual defect.
- Place a live hazard and an in-flight effect at the next round's spawn point at the moment of a clear, and confirm the player survives the next round's first seconds.
- Watch the lives display through a whole death sequence: every change matches a grant or loss event on that frame. It must not rise with no extend, and an extend earned during the sequence must show.
- Capture each changed ceremony screen; value assertions do not catch clipped text, skipped screens, or off-frame cursors.
- Exercise each named UI action through at least two configured synonym keys when multiple bindings are promised.
- Run title → attract → play → game over → entry/table → title twice to catch re-entry and persistence defects.
- Run the project's runtime smoke check after wiring browser or engine entry flow.

Keep phase, round number, and computed round parameters reachable through the project's existing debug/test boundary. Do not expose production internals more broadly than validation requires.

## Output

Produce a round parameter table, phase machine, score/extend/entry/ranking wiring, attract implementation, jingle map, and evidence for the applicable transition, persistence, screen, and runtime checks.

## Reference routing

- [arcade-system-details.md](references/arcade-system-details.md) — load the relevant section before implementing rounds, score economy, name entry, persistence, or attract mode.
- `probing-web-game-mechanics` — use for browser state injection only when changed mechanics are otherwise slow or unreliable to reach.
- `smoke-testing-web-games` — use after a browser-runtime change, not for documentation or design-only work.


## Skill: `auditing-game-screen-readability`
*Source: agentic-gamedev-skills-main*

# Auditing Game Screen Readability

## Purpose

Find display defects that tests of game state cannot see. A score popup is emitted with the right
value and drawn under a HUD panel. Two notices are each correct and land on the same line. A
warning line exists and is dimmer than the background dots. A counter is accurate and nobody can
say what it counts. Each passes every state assertion and fails the player.

These defects appear only at particular moments, so the audit is organised around moments, not
around screens.

## When to Use

- HUD elements, notices, warnings, indicators, or score popups were added or moved.
- A reviewer asked what a number or symbol means, or said something was hidden, faint, or small.
- Two events that each show a message can happen on the same frame.
- Before release, once, over the whole display.

## When Not to Use

- The question is whether a newcomer can tell what to aim for: `gating-intent-legibility`.
- No visual direction exists yet: `directing-game-visuals`.
- The build cannot be captured at chosen states. Report that, and fall back to reading the draw
  code for the checks in step 3 that need no pixels.

## Procedure

### 1. List the moments

Enumerate from the code, not from memory. Read [moments.md](references/moments.md) for the
catalogue. At minimum:

- every source of transient text: score popups, notices, banners, countdowns;
- every warning or prediction indicator, at its faintest and against the busiest background;
- every HUD counter at the instant it changes;
- the busiest effect stack the game can produce;
- every ceremony screen, including each terminal screen;
- **coincidences**: each pair of notices that can share a frame, forced to do so;
- **extremes**: each world-anchored element at every screen edge and under every HUD panel.

### 2. Capture

Arrange each moment by state injection or a scripted run, and capture at the game's native
resolution and at the smallest display scale it supports. For transient elements capture the first
frame, a middle frame, and the last. Record how each frame was produced so it can be re-captured.

### 3. Run the mechanical checks

Have the game report, per captured frame, the rectangle and draw order of every text draw,
indicator, and HUD panel — from the same data the renderer uses, never from a hand-kept list. Write them to a manifest
and run:

```bash
node <skill-dir>/scripts/check-screen-frames.mjs <manifest.json>
```

The manifest format and thresholds are in
[frame-manifest.md](references/frame-manifest.md). The script reports:

- `overlap` — two readable elements intersect;
- `occluded` — a readable element is drawn before an opaque panel that covers it. This needs a
  distinct draw order for both; when it is missing or tied, including for a panel's own children,
  the script lists the intersection as a `REVIEW` line to inspect in the frame instead of failing;
- `offscreen` — any part of a readable element is outside the viewport;
- `small` — glyph height at the smallest display scale is below the floor;
- `faint` — contrast between an element and what is behind it is below the floor;
- `brief` — a transient element is visible for less time than its length needs.

A passing run prints the manifest it read and the counts it checked. **If it prints nothing, it did
not run.** Run `--self-test` once per environment; it must report every defect class on its
built-in bad manifest.

When the project cannot emit rectangles, apply the same six checks by inspecting the frames, and
label the result `inspected`, not `checked`.

Two checks need pixels and are done on the frames themselves:

- **Stale elements.** Nothing from a previous run, phase, or mode is still drawn: an indicator left
  over in the attract demo, a notice surviving a restart, a blinking invulnerable player on an end
  screen.
- **Extent agreement.** A hazard's drawn extent is at least its active hit extent for the whole
  time it can hit, and a warning covers the area the hit will cover.

### 4. Ask an isolated reader what the HUD means

Give an agent that has seen neither the design nor the source two or three ordinary play frames
with each HUD element numbered. For each, ask: what does it count, what makes it change, and is
more of it good or bad? Compare with the design.

An element the reader cannot name is a finding even if its value is correct. If no isolated reader
can be spawned, answer the questions yourself and label the result `self-audit`; it is weaker
evidence, because you already know the answers.

### 5. Ask whether each element is needed

For every label, number, and symbol, name the decision that depends on it. If there is none, it is
a candidate for removal: a mode name that never changes, a marker repeating what an animation
already shows, a count the player cannot act on.

### 6. Repair in this order

1. **Remove** the element.
2. **Move** it to where the player is looking, or out from under what covers it. World-anchored
   text that drifts toward a HUD panel should drift the other way.
3. **Strengthen** it: size, contrast, duration, or motion that follows the direction of play.
4. **Connect** it to its cause: an animation from the in-world event to the counter it changes
   explains a counter better than a caption does.
5. **Label** it, last.

Give coinciding notices separate lines, and fold a rapid series of popups into one running total.

### 7. Re-capture

Re-run steps 2 and 3 on the changed moments only, and repeat step 4 only for elements whose
meaning was the finding.

## Validation

- Every moment listed in step 1 has a frame, or a stated reason it cannot occur.
- Each coincidence was produced on purpose; none is assumed not to happen.
- The script's self-test passed in this environment, and the real run printed its counts.
- Every `REVIEW` line was resolved by looking at the frame; none is reported as a pass unseen.
- Each finding names the element, the frame, and the check that failed. A finding that names no
  element is not a finding.
- Findings from an isolated reader are marked as such, separately from `self-audit` results.

## Output

A table of findings (element, moment, check, repair, status), the manifest or frames behind it, and
a list of moments that could not be captured.

## Limits

This audit says an element can be seen and named. It does not say that it is noticed under load
(only play shows that), that the game is understood, that the
layout is attractive, or that the display reads well on hardware the capture did not use. Colour
vision deficiency and very small physical screens need a person or a dedicated simulation.


## Skill: `auditing-gameplay-implementation-coverage`
*Source: agentic-gamedev-skills-main*

# Auditing Gameplay Implementation Coverage

## Purpose

Find missing members of behavior families. A game rarely omits a whole feature; it omits one member
of a set the code already declares — one phase that never got the second input alias, one actor
variant the freeze path skips, one saved field nobody restores. Each omission looks like working
code, because every branch present is correct.

This procedure builds an evidence-backed coverage ledger across intent, code, observable output, and
tests, then verifies the high-risk gaps without changing the audited behavior. The output is a
ledger of obligations and their status, not a repair.

## When to Use

- A change or a cross-cutting mechanic plausibly reaches several behavior surfaces, and only some
  of them were updated.
- Named high-risk families need inspection before a release.
- Forgotten-case bugs point at one family — input aliases, actor variants, save fields — and the
  question is how many more members are missing. One bug is enough when its siblings share the same
  kind of condition (the moment a set of achievements is judged); audit that set only.

## When Not to Use

- A small isolated change already covered by a direct distinguishing assertion. The ledger costs
  more than the assertion.
- A semantic divergence is already reproduced and needs a tick index; that is localization.
- A patch exists and the question is whether it is the real fix; that is repair validation.
- The question is balance, difficulty, or fun.
- A proof of exhaustive correctness is required.

## Preserve Audit Integrity

1. Record the build or snapshot under audit.
2. List defects and inconsistencies already known to the auditor. Exclude them from novel-finding
   counts, though they may remain in the report as `known`.
3. Freeze the audit method and coverage axes before investigating individual candidates.
4. Do not repair production code during the audit. A repair changes the subject and contaminates
   later findings.
5. Treat a clean result as `no confirmed gap found`, never as proof of completeness.

## Build the Behavior Inventory

Freeze a bounded audit scope before building the inventory. For a change-triggered audit, include
only surfaces the change can plausibly reach and their structurally coupled siblings. For a release
or recurring-defect audit, name the high-risk families being inspected. Record the rest in
`unexamined_scope`; do not turn either trigger into a whole-project audit by default.

Read repository instructions first, then the design/intent documents, as-built specification,
entrypoints, state/phase machine, debug/test handles, and existing tests. Resolve the project's
declared authority order before comparing them.

Inventory only values evidenced by the project:

- phases, modes, screens, rounds, and transition boundaries;
- player actions, input aliases, press/hold/release semantics, and input locks;
- actors, effects, sources/owners, identities, and lifecycle states;
- state producers and consumers, including HUD, animation, audio, persistence, and telemetry;
- reset, freeze, save/restore, death, retry, and scene/round transition behavior.

Use `references/coverage-surfaces.md` to route the inventory. Do not form the full Cartesian product;
most combinations are meaningless.

## Derive Coverage Obligations

Assign every obligation a stable `OBL-<surface>-<number>` identifier. Derive obligations from one of
these evidence classes and record which class applies:

1. **Explicit:** a specification or repository rule directly requires the behavior.
2. **Structural sibling:** code or data declares a family whose members should receive the same
   treatment, such as input aliases, actor variants, phase handlers, registry entries, or save
   fields.
3. **Metamorphic:** two routes are declared equivalent and should produce the same observed result.
4. **Producer-consumer:** a produced state/event must have every required consumer, or a consumer
   must have a producer.
5. **Boundary:** entering, leaving, pausing, restoring, dying, or restarting creates a reset/freeze/
   persistence obligation.

Do not silently convert visual similarity or naming similarity into intent. If sibling equivalence
is plausible but not authoritative, create an `intent-unknown` question instead of a defect claim.

Prefer relational obligations over isolated examples:

```text
observe(run(phase, alias_a)) == observe(run(phase, alias_b))
all scoring producers preserve an allowed source tag
every decision-changing state has a pre-decision presentation consumer
every declared event is emitted or explicitly declared silent
```

## Map the Coverage Ledger

For each obligation, map all four links:

```text
authority -> implementation path -> player/debug observable -> concrete test
```

Record `none found` rather than leaving a cell blank. Classify the row:

- `covered`: all required links exist and the test checks a concrete outcome;
- `confirmed-defect`: authoritative behavior fails in a reproducible run;
- `implementation-gap`: authority is explicit but no implementation path exists;
- `probe-gap`: behavior exists but no test directly distinguishes it from the omitted case;
- `presentation-gap`: behavior changes a player decision but required feedback is absent;
- `spec-conflict`: authoritative artifacts or spec and implementation disagree;
- `intent-unknown`: a plausible sibling relation lacks authority;
- `unverified`: evidence is insufficient or the required path cannot be exercised.

A smoke test is not mechanic coverage. A test counts only when its expected value or relation would
fail if the member under audit were omitted.

## Search the Negative Space

Compare family membership rather than reading only implemented branches. Use fast textual and
structural searches to census both sides of each relation:

- phase declarations versus phase update/draw/input/audio/reset branches;
- input aliases versus every phase that accepts the action;
- actor/effect types versus collision, scoring, freeze, draw, audio, and cleanup paths;
- event registries versus emitters and explicit silence declarations;
- saved fields versus initialization, serialization, restoration, and migration;
- decision-changing state versus persistent pre-decision display;
- debug state versus every rule state needed for a mechanical check;
- spec rules versus concrete test assertions.

Prioritize separately implemented siblings, negative branches, boundary ticks, and cross-system
consumers. Use pairwise coverage when more than two independent axes interact; escalate to a larger
combination only when causality or the code path requires it.

## Verify Candidates

Verify in this order without editing audited behavior:

1. Confirm the obligation's authority and quote or cite its exact source.
2. Confirm the suspected path is reachable in the current build.
3. Create the smallest state setup and input/event sequence using the existing debug handle or
   harness.
4. State the expected concrete value or relation before running it.
5. Capture the observed value, phase, event, screenshot, or persisted record.
6. Run an inverse case where the obligation should not apply.
7. Downgrade to `unverified` or `intent-unknown` when any required evidence is missing.

For a visual obligation, inspect the reached screen; state-only telemetry cannot prove presentation.
For a test gap, provide the proposed assertion and the omission it would distinguish, but do not add
the test unless the user also requests implementation.

## Report

Return the `CoverageGapReport` defined in `references/coverage-gap-report.md`. Lead with confirmed
novel defects, then implementation/presentation/probe gaps, conflicts, questions, and covered
high-risk obligations. Include known exclusions and unexamined scope.

Do not report a coverage percentage unless the obligation set was frozen before candidate review and
the denominator is included. On a live build with no known defect denominator, report precision of
adjudicated findings and coverage deltas, not recall.

## Validation

- Every reported defect has authority, reachability, expected outcome, observed outcome, and an
  inverse or reason it is impossible.
- Every `probe-gap` names a specific omission that the proposed assertion would detect.
- Every obligation is derived from evidence rather than an imagined feature.
- The frozen scope follows the trigger, and unrelated surfaces are recorded rather than audited.
- Known findings are excluded from novel-effect claims.
- Important unexamined combinations appear in `unexamined_scope`.
- The audit makes no production behavior change.


## Skill: `building-era-authentic-game-audio`
*Source: agentic-gamedev-skills-main*

# Build Era-Authentic Game Audio

Build a small audio subsystem for the game in front of you. Derive its musical and sonic
identity from gameplay, then implement it in the host engine with explicit hardware-like
constraints and machine-checkable contracts.

## Core rules

- Inspect the game before choosing sounds. Design from actions, consequences, hazards,
  pacing, rounds, and attract-mode behavior rather than from a preset catalogue.
- Treat silence and `no BGM` as valid results. Do not force continuous music onto a game
  whose rhythm is already carried by movement or event sounds.
- Keep game logic behind an event boundary: game code emits abstract names; an audio bus
  resolves them through the active game kit; an adapter plays resolved program data.
- Keep named programs in the per-game kit, never in the shared synth.
- Represent BGM cues, SEs, and jingles as deterministic data when the host permits it.
  Make duration, voice use, loop boundaries, and variation seeds measurable.
- Fix and clamp the primitive set and master chain before authoring the kit. Recombine the
  fixed set per game; do not add a new synth primitive merely to rescue one sound.
- Distinguish **era-inspired** from **hardware-faithful**. Claim hardware fidelity only when
  a named target and verified capability/timing constraints are in scope.
- Tune sibling sounds together under gameplay load. A good isolated sound can still make a
  bad kit.

## Workflow

### 1. Discover the host and gameplay

Read repository instructions, game rules, runtime entry points, event/state transitions,
existing audio code, tests, and build commands. Identify:

- engine and available audio APIs;
- whether an audio bus, synth, mixer, or asset pipeline already exists;
- player actions and consequences that require immediate feedback;
- rare cabinet/state moments that deserve a jingle;
- gameplay variables that could drive intensity or arrangement;
- attract/demo mode and its sound policy.

Preserve an existing sound architecture when it already provides the required boundary.
Repair or extend it instead of installing a parallel audio stack.

### 2. Freeze the audio contract

Read [hardware-profiles.md](references/hardware-profiles.md). Choose and record:

- fidelity level: `era-inspired` or `hardware-faithful`, plus a named target for the latter;
- primitive set and physical/logical voice limit, plus the policy for two note-starts landing
  on one voice in the same tick;
- BGM mode: `none`, `fixed-loop`, `seeded-loop`, `layered-adaptive`, or `event-music`;
- channel arbitration and ducking policy;
- deterministic seed ownership and replay behavior;
- duration, step-count, density, and loop-tail budgets.

For browser targets with game-owned audio, also freeze a host-visibility policy. Hidden pages
must promptly silence or suspend output; visible pages may restore only continuous audio that
the current game state still requests. Preserve user mute, game pause/end, demo-sound, and
browser activation gates across both transitions.

Do not author sounds until this contract is stable. Change it later only when gameplay
evidence shows that the chosen capability model cannot express the required feedback.

### 3. Map gameplay moments

Classify every candidate moment as `sfx`, `jingle`, `bgm`, or `none`. Include expected
frequency, priority, concurrency, and demo behavior. Write a one-line target before coding,
for example:

```text
player:fire — dry narrow pulse, instant attack, readable at eight shots/second
enemy:split — two-step downward metallic tear, distinct from player damage
jingle:clear — compact rising phrase, celebratory but shorter than the ready cadence
```

Prefer shared cabinet vocabulary (`coin`, `start`, `warning`, `jingle:clear`) when it is
semantically correct. Use game-specific names when they make game code clearer.

### 4. Build or adapt the event boundary

Read [audio-contract.md](references/audio-contract.md) when implementing the runtime.
Maintain this dependency direction:

```text
game -> emit(event) -> bus -> kit/alias resolution -> adapter -> synth/output
```

Put mute/demo gating, per-frame repeat caps, priority, and event logging in the bus. Provide
a silent/mock adapter so headless tests can assert resolved program IDs without audio output.
On browser targets, bind `visibilitychange` once at the host boundary and forward it to the
bus or adapter; do not duplicate lifecycle listeners in gameplay code. Treat host-provided
audio behavior as authoritative when the pinned engine or library already owns this lifecycle.

### 5. Author BGM

Read [composition-workflow.md](references/composition-workflow.md) when the chosen BGM mode
is not `none`. Apply the generalized pipeline:

1. plan intent, form, tempo, loop length, and voice roles;
2. select or generate motifs/patterns;
3. realize roles onto constrained voices;
4. apply timbral techniques without breaking the voice budget;
5. finalize a deterministic timeline and loop diagnostics.

When sections change with gameplay (areas, phases, a timeline), align each change with the
gameplay boundary it serves and measure the offset; musical-boundary quantization alone makes the
music seconds late.

Prefer short recognizable cells, deliberate rests, and gameplay-responsive density over a
modern full arrangement. Keep variation structural enough to matter but bounded enough that
the cue retains identity.

### 6. Author SEs and jingles

Read [sound-effect-workflow.md](references/sound-effect-workflow.md). Design sibling sounds as
one kit, then author them from the fixed primitive set. Use short one-shots for repeated
feedback and short phrases for rare state changes. Starting caps:

- SFX duration: `<= 0.6s`;
- jingle duration: `<= 1.6s`;
- steps per program: `<= 24`.

Override these only in the frozen contract and add a test for the new budget. Keep cabinet
chimes slightly behind foreground play; never let a jingle mask control feedback.

### 7. Integrate and arbitrate

Wire abstract events at the gameplay source. Avoid synthesizer calls in entities, scenes,
or rules code. Define a collision policy before testing dense play:

1. preserve player-control feedback and danger warnings;
2. preserve consequences needed for causality;
3. duck or drop reward/ambient sounds;
4. reduce BGM ornaments before silencing essential SEs.

Resolve the collision policy per scheduler tick, not only per note: allocate voices in priority
order within the tick, and apply the declared same-tick policy to the requests that lose. Two
starts on one monophonic voice in one tick are one sound however the host mixes them, and a
per-frame repeat cap does not change that.

Expose the smallest meaningful control surface, usually zero to two continuous gameplay axes.
Clamp it and derive tempo, density, register, arrangement, timbre, or variation intent inside
the kit. Add another exposed axis only when it represents an independent gameplay variable;
never swap to an unrelated sound identity merely because a control crosses a threshold.

### 8. Validate before declaring completion

Read [verification.md](references/verification.md). Require all applicable gates:

- schema, alias, ID, duration, step-count, voice-limit, and event-coverage checks;
- deterministic replay for fixed options and seed;
- matched note starts/releases and bounded loop tails;
- mock-adapter assertions for emitted events, mute/demo gates, and repeat caps;
- host-visibility assertions for game-owned browser audio, including hidden emission
  suppression and state-correct restoration;
- rendered or captured output measured for silence, clipping, onset and tail, with levels
  compared inside each co-occurrence group rather than across the whole game;
- runtime smoke test in the real engine or browser;
- stress test at realistic maximum event density;
- multi-seed comparison for generated BGM/SE variation;
- low-volume audition of the complete sibling kit during actual play.

When the project can emit the generic manifest described in
[audio-contract.md](references/audio-contract.md) — derived from runtime kit data, never
hand-maintained beside it — run:

```bash
node <skill-dir>/scripts/validate-audio-kit.mjs <manifest.json>
```

A passing run prints the artifact it read and the counts it checked. **If it prints nothing,
it did not run**; fix the invocation before believing the exit code.

When maintaining or modifying the bundled validator, also run:

```bash
node <skill-dir>/scripts/validate-audio-kit.mjs --self-test
```

Otherwise port the same invariants into the project's native test suite. Do not require a
second manifest if it would become an unsynchronized duplicate of typed runtime data.

## Completion report

Report the implemented event boundary, hardware profile, BGM mode, event coverage, generated
program/cue counts, arbitration policy, validation commands, and remaining listening risks.
State explicitly when audio is era-inspired rather than an exact hardware emulation.

## Reference routing

- Read [hardware-profiles.md](references/hardware-profiles.md) whenever choosing constraints.
- Read [audio-contract.md](references/audio-contract.md) when building the bus, kit, adapter,
  mock, or validation manifest.
- Read [composition-workflow.md](references/composition-workflow.md) when implementing BGM.
- Read [sound-effect-workflow.md](references/sound-effect-workflow.md) when designing SEs or
  jingles as part of the integrated kit.
- Read [verification.md](references/verification.md) before final validation and handoff.


## Skill: `creating-godot-procedural-audio`
*Source: agentic-gamedev-skills-main*

Use this skill for audio synthesized inside a Godot project.

Artifacts and boundaries:
- If a project directory is known, put the full audio plan in `<PROJECT_DIR>/SOUND_DESIGN.md`.
- Keep an existing README `Visual And Audio Direction` or `Required sounds` section to a short summary, updated only when direction changes.
- Implement through a small project-specific module such as `<PROJECT_DIR>/audio_controller.gd`; keep `main.gd` as orchestration.
- Reuse the project's existing `audio_synth.gd`. Copy `assets/audio_synth.gd`, resolved relative to this loaded skill, only when the project has none. If the project's copy differs from the bundled one, keep the project's copy, which may hold intentional edits, and report the difference.
- Map unfamiliar project/concept visual tags to the nearest material, geometry, motion, or atmosphere family and record the mapping in `SOUND_DESIGN.md`.
- Continuous sounds should expose a minimal control surface: `start_<sound>()`, `update_<sound>(params)`, `release_<sound>()`, and `stop_<sound>()`. Headless/no-op handles must preserve the same calls so tests can verify state transitions without playback.

Rules:
- Use built-in Godot audio; external files require explicit project permission.
- Keep event families semantically stable within a game: score, danger, damage, and state change should have distinct timbral identities.
- Vary waveform, pitch, envelope, modulation, rhythm, and density between games; do not reuse a global beep vocabulary.
- Prefer generated sample streams; use `AudioStreamGenerator` only for required real-time synthesis.

Workflow:
1. Derive sound character from mechanics and visual direction.
2. Choose 1–2 base waveforms and modulation.
3. Define event-to-timbre mappings.
4. Make combo, speed, danger, or difficulty audibly modulate at least one event.
5. Implement through a small audio responsibility module.

Read `references/sound-design-guide.md` for event catalogues, synthesis patterns, and checks. Reusable primitives are in `assets/audio_synth.gd`.

## Companion skills

- `directing-game-visuals` produces `<PROJECT_DIR>/VISUAL_DESIGN.md`, which sound character should derive from.
- `scaffolding-godot-mini-games` ships the template `audio_synth.gd` referenced above; copy this skill's `assets/audio_synth.gd` only when no template copy exists in the project.


## Skill: `critiquing-own-response`
*Source: agentic-gamedev-skills-main*

# Critiquing Own Response

Use only when the user explicitly requests critique of the agent's own immediately preceding response and that response exists. Analyze that response only, not the user, unrelated turns, or the whole conversation. This same-model critique shares the original answer's blind spots; it is advisory and never verification or formal review of a high-impact change.

Write entirely in the primary language of the preceding response.

## Procedure

1. State the response's central claim or recommendation in one sentence.
2. Identify the assumptions it depends on, prioritizing any whose failure would invalidate the claim.
3. Point to specific skipped reasoning, overreach, or conflict with an earlier constraint.
4. Give a concrete counterexample or alternative the response omitted.
5. Separate verified evidence from asserted but unverified claims.
6. State whether the findings raise, preserve, or lower confidence, and name the finding that moved it.

Every finding must cite a specific claim, assumption, or step in the preceding response. Do not manufacture weaknesses; when a category has no real finding, say so briefly.

## Output

```text
Core claim:
Important assumptions:
Potential failure modes:
Counterexamples or alternatives:
Evidence still needed:
Revised confidence: higher | unchanged | lower
```

Close with the single most useful next check when one exists. Do not assign a numeric confidence score or rewrite the answer; the user decides what to act on.


## Skill: `curating-game-concept-portfolio`
*Source: agentic-gamedev-skills-main*

# Curating a Game Concept Portfolio

Turn an existing pile of concepts into a small decision-ready portfolio. The goal is not to declare one speculative winner. Preserve distinct design hypotheses while removing redundancy and candidates with demonstrated core failures.

## Core rules

- This skill is self-contained; it must work from natural-language concept descriptions alone.
- Do not require prior stress-test output. If such evidence exists, use it; otherwise preserve uncertainty.
- Do not use a weighted `fun` score or prose appeal as the primary selector.
- Theme, art direction, setting, and content volume do not establish mechanical diversity.
- Preserve stable IDs and show equal-format normalized mechanism fields before or beside pitch prose.

## Inputs

Accept any of:

- a brainstorm list;
- design notes or pitch blurbs;
- normalized concept records;
- concepts plus prototype/telemetry evidence;
- a requested portfolio size and optional business or implementation constraints.

Default portfolio size: 4 concepts.

## Workflow

1. **Normalize each concept.** Read [references/normalization.md](references/normalization.md). Extract a mechanism signature and keep unknown mechanical details explicit.
2. **Respect demonstrated failures.** Exclude only concepts with a non-empty reason, accepted evidence type, and provenance for `hard_reject`. A prior stress-test label is not enough by itself. Do not invent negative evidence because details are missing.
3. **Cluster structural duplicates.** Strip theme nouns and compare normalized signatures using [references/structural-similarity.md](references/structural-similarity.md). Require pairwise compatibility throughout a cluster so single-link chains cannot merge distant endpoints. If JSON records are available, `scripts/curate_portfolio.py` can perform a deterministic first pass.
4. **Compare evidence locally.** Within a duplicate cluster, one candidate dominates another only when at least two supplied evidence dimensions overlap, it is no worse on every shared dimension, and it is strictly better on one. Missing evidence is unknown, not zero. Preserve the whole non-dominated frontier for global coverage selection.
5. **Select for coverage.** Choose at most one concept per duplicate cluster while considering every frontier member as the possible representative. Maximize distance from already selected mechanism signatures. Evidence breadth may break distance ties, but must not erase structural coverage.
6. **Preserve useful uncertainty.** Keep a high-uncertainty concept when it occupies a distinct structural region and its key uncertainty can be cheaply tested.
7. **Build the portfolio.** For each selected concept state: why retained, key decision, strongest evidence, main risk, unresolved question, and smallest next test. If the user requests one recommendation, recommend what to prototype first based on expected information gain and implementation cost—not what is guaranteed to be the best final game.
8. **Place review before material investment.** Use [references/human-review.md](references/human-review.md). Interactive work may request approval or preference at this boundary; unattended or batch work must complete as `review_pending` without inventing human input.

## Evidence encoding

When structured data is useful, optional evidence dimensions are ordinal `0..3`:

- `decision_evidence`
- `strategy_evidence`
- `skill_evidence`
- `learning_evidence`
- `risk_reward_evidence`
- `feasibility_evidence`

Interpretation: 0 = negative evidence, 1 = weak/ambiguous, 2 = positive reasoning/trace evidence, 3 = positive executable or observed human evidence. Human evidence qualifies only with a named test context, recorded observation, and provenance. Missing means unknown and is excluded from dominance comparison.

Imported stress-test statuses retain their source/method provenance. Do not automatically translate `fails`, `weak`, `unknown`, or `survives` into `hard_reject` or any ordinal evidence score.

Read [references/script-contract.md](references/script-contract.md) before running the bundled script.

## Routing and handoff

Use this skill for coverage-based triage of a supplied set. Use `exploring-game-design-space` to generate a broader hypothesis slate, or `stress-testing-game-concepts` to adversarially audit one or more existing candidates. Neither is a prerequisite. When records are handed over, preserve stable IDs, normalized signatures, unknowns, and provenance.

## Output

Produce 3–5 concepts unless the user requests another count. Use [references/portfolio-output.md](references/portfolio-output.md). Include a short coverage note describing how the selected concepts differ mechanically and a brief rejection summary for materially important discarded clusters.

## Completion criteria

- natural-language inputs can be curated without another skill;
- structural duplicates do not consume most final slots;
- no candidate is removed solely because its prose is less polished;
- hard failures are distinguished from unknowns;
- selected concepts represent different design hypotheses or explicitly justified close variants;
- every selected concept has one falsifiable next question.
- review records keep preference, observed human evidence, and approval distinct, and batch work can finish as `review_pending`.


## Skill: `designing-mini-games`
*Source: agentic-gamedev-skills-main*

Design or audit compact games for any input scheme. This skill owns rules, controls, scoring, hazards, difficulty intent, and engine-neutral invariants—not rendering, collision code, audio implementation, or numeric tuning.

Keep constants qualitative unless a balance claim requires a threshold. Defer frame counts to implementation from the intended action cycle. When deterministic generation does not exist yet, specify the seed/precheck invariant and mark the first-case check for implementation-time validation.

## Core Rules

- Express the core experience in one sentence. Fix button count and the role of each phase/button before secondary systems; respect a brief's count and record the **physical binding** for every action so screens cannot invent conflicting keys.
- Game-over is single, visually obvious, and follows from a hazard or world-state collapse — never from a "did not press" punishment.
- Make every available monotonous policy strictly worse than skilled play: idle and mashing always; hold-only for one-button; single-button spam and hold-everything for multi-button.
- Score in-world causes (precision, graze, chain, route, pressure cash-out), never raw input facts. Keep survival score only when survival is the mastery signal and name the skilled pattern that separates it from monotony.
- Add state only for a new player decision. Each important variable needs a trigger, in-world feedback (never only a HUD number), and a decision purpose; otherwise remove it. Zero-state designs are valid when geometry/physics alone creates decisions—say why.
- Pair safety/power inputs with a readable cost such as lost score, drain, exposure, hitbox, speed, pressure, or recovery.
- Name which quantities scale and why. Default smooth motion/spawn pressure to `sqrt(difficulty)`; use steeper scaling only for intentional escalation.
- For every balance-critical monotony claim, give at least one testable, engine-neutral implementation invariant.

One-button-specific rules:

- One binary input only: press, hold, release—no second key, chord, or swipe.
- Explicitly justify unused phases; never add a meaningless action to fill a table.

## Design Procedure

1. **Associate:** state the first images/sensations. For contradictory seeds (for example, `on_pressed:jump` plus `on_pressed:shoot`), read the reference guide §7 and treat the contradiction as tension; do not discard one side.
2. **Deviate:** record the first obvious mechanic, forbid it, and explore an opposite, negation, or extreme.
3. **Commit:** state the momentary core experience, then fix button count, bindings, and phase/button roles.
4. **Harden:** define decision-making state, triggers, in-world feedback, and safe/risky tradeoffs.
5. **Reject monotony:** explain why every applicable monotonous policy loses and why remaining inputs still create skill when a phase is unused.
6. **Specify economy:** define causal score events and justified difficulty scaling.
7. **Sketch invariants:** state the implementation rule behind each risky claim; expand pulses, shields, charge, combos, and repeated score windows with `implementing-gameplay-invariants`.
8. **Verify:** run reference guide §9. If implementation exposed an emergent behavior, document it and explicitly preserve it as a design revision or reject it.

> Treat seeds as stimulus for steps 1–2. From step 3 onward, do not be bound by them. A finished design that no longer references the original tags is fine.

For a new design, deliver: name/slug, seeds, core mechanics, state/tradeoff, object specifications, design-principle analysis, novelty basis, similarity check, causal scoring, difficulty intent, controls/bindings, and implementation invariants. Use reference Appendix A as a layout example.

## References

- `references/mini-game-design-guide.md` — detailed principles, input/movement tables, contradiction handling, checks, output format, and SCAMPER prompts.
- `implementing-gameplay-invariants` — translate risky balance claims into code-level checks.
- `maximizing-game-feel` — use after rules/balance stabilize or when polish affects play.


## Skill: `designing-minimal-game-rules`
*Source: agentic-gamedev-skills-main*

# Designing Minimal Game Rules

Produce a small rule machine that survives basic rule, strategy, and reachability attacks before implementation. Reject candidates whose appeal depends on numeric tuning, manual content, exception rules, or presentation quality.

## Core test

Every surviving candidate must answer:

```text
What does the player want?
Why is that same thing dangerous?
Why does safe play lose score?
Why does high-score play damage the future?
Does this happen without exception rules?
```

The target is a discrete-state, turn-based, or step-based game using a small board, queue, gauge, list, slot set, or similar state space. Do not apply this workflow to real-time physics or precision-action games.

## Input

Use the available seed to identify:

- priority conflict axis;
- score source, danger source, and their causal connection;
- candidate state spaces;
- obvious dominant strategies and premature genre assumptions to attack;
- which quality-dependent elements must be removed.

Infer missing fields and label the assumptions.

## Workflow

### 1. Generate conflict cores

Create eight one-sentence candidates in the form “The player wants A, but A also creates danger B.” Reject renamed genres, separated score/danger systems, manual level design or content volume, high implementation load, and candidates defeated by always-wait, always-defend, always-maximize, or always-minimize. Keep the smallest three.

### 2. Specify three rule machines

For each, define: name, strange core, conflict axis, diagnostic label, state variables and initial state, player operations, automatic update, score, failure, turn order, and invariants. If entities move, state whether accumulated state travels with them or remains in place.

### 3. Break rules and strategies independently

Read [breaker-roles.md](references/breaker-roles.md), then run its Rule Breaker and Strategy Breaker against each candidate. Use independent subagents when the runtime supports them; otherwise use isolated sequential passes that see only the candidate and preceding findings. Breaker passes report defects and must not silently repair them.

For every strong simple strategy, ask whether it succeeds without reading current state. Explicitly test greedy use of every visible score/danger value and any fixed contextual targeting rule.

### 4. Edit by reduction

Repair only after breaker findings. Apply the canonical repair order in [breaker-roles.md](references/breaker-roles.md); keep repairs reductive and causal rather than additive. Do not add rescue actions, exception events, currencies, shops, complex AI, or local numeric patches.

### 5. Trace or simulate

Run the Simulation Breaker rules in [breaker-roles.md](references/breaker-roles.md). Use exact simulation only when rules are sufficiently defined; otherwise provide a labeled 3–5 turn manual trace and mark uncertain conclusions.

Record survival, score, failure reason, operation usage, unused variables, repeated best actions, action economy, visible-greedy results, and reachability. Numeric comparison diagnoses structure here; it is not permission to tune the game into working.

### 6. Reduce again

Remove unused or duplicate variables, unused operations, extra failure conditions, exception rules, numeric-only repairs, and genre-shaped residue. State the strangest structural feature that remains. If none remains, report that the result may be safe but weak.

### 7. Produce the result

Load [final-output-template.md](references/final-output-template.md) only at output time. Keep the audit log compressed, distinguish exact simulation from manual trace, and justify any high-cost element such as physics, precision input, shops, deckbuilding, complex AI, solver-dependent generation, rescue rules, exception events, or status effects.

## Completion criteria

- all terms, targets, and same-turn ordering are defined;
- score and danger are causally coupled;
- no tested simple strategy dominates without state reading;
- automatic danger growth is compatible with the player's action economy;
- the scoring target and failure condition are reachable under at least one tested policy;
- every remaining variable and operation changes a decision;
- uncertainty and rejected candidates are visible in the output.

## Companion skills

- Use `designing-mini-games` instead when the input is already a formed action-game concept.
- Use `evaluating-gameplay-balance` for an implemented game's telemetry and tuning, not for this pre-implementation rule reduction.


## Skill: `designing-retro-arcade-sound-kits`
*Source: agentic-gamedev-skills-main*

Use this skill to design a compact, era-authentic arcade sound kit and prove it stays event-like rather than turning into background music. It assumes an event-boundary architecture: game logic emits abstract event names and a separate audio layer resolves each event to a program and plays it.

## Core Rules

- **Event boundary.** Game code emits abstract event names (e.g. `emit("laser")`); it never instantiates or calls the synth directly. The audio layer owns the event -> program mapping and playback.
- **Design from gameplay moments, not synth presets.** List the moments the player must hear first, then decide which need sound.
- **Classify each moment as SE, jingle, or nothing.** Do not give every state transition a sound.
  - SE = short, repeated gameplay feedback: player actions (shot, dash, place, rotate, confirm), consequences (hit, block, collect, miss, split, capture), warnings (low timer, nearby threat, invalid move), and ambient events that affect play (spawn, wave step).
  - Jingle = rare state changes that should read as a musical phrase: start/ready, bonus or major reward, wave/stage clear, danger entering a new phase, final miss / game over.
- **Keep it readable under load.** Repeated SEs must stay distinct when several fire in one frame; rare jingles must not mask player-control feedback.
- **Write a one-line sound target before coding each sound** (e.g. `// wave clear: rising 5-note glassy arpeggio`). Author to the target, not to whatever the synth happens to produce.
- **Per-game identity.** Each game ships its own kit; do not reuse a sample kit unchanged, and derive variants from your own programs, not from another game's.
- **Era authenticity.** Recombine a fixed primitive set (oscillators, LFSR/metallic noise, distortion, bit-crush) through one fixed, clamped master chain. Add no new synth primitives, no samples, no long modern tracks. The fixed master chain is what keeps the "1980 board" character regardless of how a kit is built.

## Workflow

1. List the moments the player must hear from the game design.
2. Classify each moment as SE / jingle / none.
3. Write a one-line sound target for each chosen sound.
4. Choose event names: reuse shared cabinet vocabulary when it fits (`coin`/`start`/`hit`/`warning`/`jingle:bonus`); use game-specific names (`gun:fire`, `window:clean`) when they make the code clearer, and map them to local programs via aliases.
5. Author each program from the primitive set; set a clamped master tone for the kit.
6. Validate against the budget and loudness checks below before finishing.

## Validation (required)

A sound kit is not done until these pass:

- **Budget, enforced by an automated test.** Cap SFX and jingle length and step count so SEs cannot drift into background music. Starting caps: SFX <= ~0.6s, jingles <= ~1.6s, <= ~24 steps per program. Wire this into the test suite, not just a manual check.
- **Relative loudness.** Tune each SE against its sibling events in the same kit, not in isolation. Foreground actions (shots, hits, warnings) must stay readable during play; cabinet chimes (coin/start/game-over) sit slightly behind foreground play. The most frequent feedback sound (a pickup, a step, a shot) is the one most often buried: compare it directly against the music or engine bed it plays over, and give it its own register if it cannot clear the bed on level alone.
- **Demo/attract muting.** Attract-mode sounds pass a `demo` flag (or equivalent) so they can be suppressed by a demo-sound setting.
- **Output level, measured.** Render or capture each sound through the real output chain and check its peak; a kit whose ordinary sounds peak at a few percent of full scale is inaudible, and a conservative master gain is the usual cause. Aim the loudest event near, but below, the clipping ceiling and let the others take their places under it. A dynamics compressor used as a limiter ducks short sounds far more than long ones; measure through it, or use a clipper that only rounds peaks.
- **Pitch set.** When the game also has music, decide per event whether it is meant to sit in the music's key. Mark those that are (typically frequent feedback and reward sounds) and assert that their pitches, including chain or level variants, belong to the scale; a step that rises by a fixed interval drifts out of key unintentionally, so step such sounds along the scale. Dissonance, chromatic rises, and alarms are legitimate choices: declare them as intended exceptions with a one-line reason instead of forcing them into the scale. The test catches undeclared clashes, not deliberate ones.
- **Safety.** With aggressive distortion/noise programs, audition at low speaker/headphone volume. Safety governs how you listen, not how quiet the kit is.

## References

- `references/sound-kit-reference.md` — SE-vs-jingle table, starting loudness ranges, budget caps, and a generalized worked kit example. Read when authoring a kit.
- `references/reference-implementation.md` — one concrete realization of the event-boundary runtime (the four layers, program-as-data, fixed clamped master chain, bus-level guards, mock-adapter testing, data-driven validation). Read when building or evaluating the system that plays the kits, not when authoring a single kit.


## Skill: `developing-with-crisp-game-lib`
*Source: agentic-gamedev-skills-main*

# Developing with crisp-game-lib

## Workflow

1. Inspect the existing project before choosing a setup. Preserve its pinned library version, entry style, helpers, and test harness.
2. For a new project, choose CDN/classic-script or npm/bundler setup. Read [project-setup-and-modes.md](references/project-setup-and-modes.md) before creating entry files or selecting a version.
3. State each named action and its physical bindings before coding. For a one-button game, state whether press, hold, or release acts and which phases are intentionally unused.
4. Implement one clear frame order: input → state/physics → spawning → drawing/collision → scoring → game over.
5. Apply the runtime contracts below and validate only behavior the change can reach. A new game or entry-point/input/audio/loop change needs a real-browser runtime check; a localized fix needs the affected check plus startup smoke.
6. After the first working loop, record any interesting emergent behavior before deciding whether a collision artifact, draw-order effect, or physics interaction is a bug or a better mechanic.

Use `if (!ticks) { ... }` for first-frame initialization in classic-script projects. In a bundler project, follow the existing `init({ update, title, description, characters, options })` entry style.

## Runtime contracts

- **Use documented APIs only.** Test mocks may expose globals absent from the browser bundle. Consult [api.md](references/api.md) for exact signatures, colors, sounds, collision properties, and options; use standard JavaScript or define any missing helper yourself.
- **Drawing order is collision order.** A shape detects only shapes drawn earlier in the same frame. Draw targets first and detectors second.
- **Treat `input.isJustPressed` as unified input.** It merges keyboard keys and pointer input. Use `keyboard.code[...]` for a named keyboard action and `pointer.isJustPressed` for pointer-only input. Unified input is appropriate for “any input starts.”
- **Define bindings once per named action.** Every phase must read the same synonym set. Multiple physical keys bound to one named action do not create additional game actions.
- **Keep library-owned and game-owned arcade cycles separate.** The normal cycle uses `title`, `description`, library score rendering, and `end()`. A custom attract/ceremony/name-entry cycle owns all of those. Read [project-setup-and-modes.md](references/project-setup-and-modes.md) before implementing or changing a custom cycle.
- **Verify audio audibly.** For built-in audio on crisp-game-lib 1.5.0+, load both algo-chip globals before the bundle and verify `algoChipSession != null` after first input. Missing globals silently disable `play()` and BGM.
- **Use current particle syntax.** Call `particle(pos, { count, speed, angle, angleWidth })`; do not introduce the legacy positional form.
- **Avoid `white` for visible art.** It matches the background across bundled themes. Use another color or a `light_*` variant.

Minimal collision pattern:

```javascript
color("red");
enemies.forEach((enemy) => box(enemy.pos, 10));

color("blue");
if (box(player.pos, 8).isColliding.rect.red) {
  end();
}
```

## Conditional references

- Read [api.md](references/api.md) whenever exact library behavior matters. Its API enumeration is canonical; do not reconstruct it from memory.
- Read [examples.md](references/examples.md) only when a complete loop matching the requested control or game pattern would reduce implementation risk.
- Read [project-setup-and-modes.md](references/project-setup-and-modes.md) for CDN/npm skeletons, version pinning, default input bindings, custom arcade ownership, or headless-simulator tester constraints.

## Validation

Check the applicable items in a real browser:

- startup has no console error or uncaught exception;
- controls map only to their named actions in every reachable phase;
- collision direction and draw order match the intended rule;
- score and game-over behavior match the chosen ownership mode;
- audio produces sound after user activation when audio changed;
- pointer/touch input works when the game claims mobile support.

When the project's automated harness runs games through a headless crisp-game-lib simulator, also apply the tester contract in [project-setup-and-modes.md](references/project-setup-and-modes.md). Do not impose that contract on other projects.


## Skill: `directing-game-visuals`
*Source: agentic-gamedev-skills-main*

Make visuals communicate play state rather than merely decorate it. Put the full plan in `<PROJECT_DIR>/VISUAL_DESIGN.md` when a project is known; keep any existing README/design visual-audio section to a short summary, updated only when direction changes. If tags are absent, derive and label 2–3 `concept-derived` tags from the concept's material, geometry, motion, or atmosphere.

Core rules:
- Establish one protagonist, one primary danger, and one primary reward before detail.
- Assign every palette color a gameplay role.
- Feedback must be legible without UI text: motion, shape, impact, timing, contrast, and sound hooks should carry meaning.
- Keep the center readable; push noisy texture and secondary motion to the periphery unless the mechanic demands otherwise.
- Transform familiar template symbols through the game's own visual logic.

Workflow:
1. Extract mood, material, geometry, and motion from the concept or constraints.
2. Synthesize one visual phrase for the whole game.
3. Map mechanics to visual state changes and feedback effects.
4. Choose a 3-5 color palette with explicit gameplay roles.
5. Validate protagonist, danger, and reward in one still frame without HUD text.
6. Only when implementation and probing are in scope, expose stable palette roles and HUD anchors as **runtime-readable data** shared by drawing and semantic probes. Do not require fixed coordinates for responsive/scene-graph layouts or turn visual-direction-only work into code changes.

When pixel-art generation will follow, include an asset handoff: what remains procedural, what becomes assets, palette constraints, and readability acceptance criteria.

Read `references/visual-design-guide.md` for pattern tables, checklists, and the anti-generic visual addendum template.


## Skill: `dispatching-agent-work`
*Source: agentic-gamedev-skills-main*

# Dispatching Agent Work

Route work without coupling the decision to one vendor's model names or agent APIs. When dispatch mode is active, keep the current conversation as the coordinator and prefer a separate worker for substantive execution. Otherwise prefer the smallest execution unit and lowest sufficient model role that can meet the success criteria reliably.

## Workflow

### 0. Confirm activation and duration

Proceed only when the current request or an authoritative host or repository instruction explicitly asks for dispatch or execution-boundary selection, or when a previously and explicitly established dispatch mode remains active in the conversation. Mentioning, reviewing, or editing this skill does not activate dispatch. Complexity, duration, cost, or possible parallelism alone does not activate it. When the current request provides no activation and no established dispatch mode is active, continue with the current agent under normal host policy.

Distinguish one-request activation from **dispatch mode**. A request to dispatch or delegate one objective applies only to that objective. A request such as "enter dispatch mode," "act as an orchestrator," or an authoritative instruction establishing that role activates dispatch mode for later objectives in the same conversation. Keep that mode active until the user asks to leave it or an authoritative instruction changes the role. Do not mistake a request to inspect, review, or edit this skill for activation.

In dispatch mode, treat the current agent primarily as a coordinator. Proactively dispatch every substantive objective that has a self-contained handoff and success criterion; the user does not need to repeat "dispatch" on each turn. Keep only clarification, routing, coordination, synthesis, and genuinely trivial one-step actions in the current conversation. Do not create an empty worker merely to await an objective: collect enough task content for a lean handoff first.

Activation permits routing analysis but does not override host policy or broaden authority. Before considering a boundary, remove any backend that the host forbids or that requires authorization not present in the current request.

### 1. Capture the dispatch contract

Extract only:

- objective and success evidence;
- answer, diagnose, change, monitor, or schedule intent;
- files, systems, and people in scope;
- approval and destructive-action boundaries;
- persistence, follow-up, deadline, and isolation needs;
- any explicitly requested model, backend, or skill.

Do not broaden authority while delegating. Preserve an explicitly requested model or execution boundary when the host supports it.

### 2. Discover host capabilities

Inspect available tools and policies instead of assuming that the host supports tasks, subagents, worktrees, model overrides, waits, or approval forwarding. Read [execution-backends.md](references/execution-backends.md) when more than one backend is available or a fallback is required.

When the destination is the Codex app and a separate user-visible task may match, read [codex-app.md](references/codex-app.md) before dispatching.

### 3. Choose the execution boundary

Classify the instruction before selecting a boundary. Reuse a worker only when the instruction is affirmatively a continuation of that worker's objective and has the same artifact surface, authority, lifecycle, required model role, and required reasoning effort. Assess the required model role and effort fresh for the instruction before comparing them with the worker. If any dimension differs, is unknown, or has not been checked, treat the instruction as a new objective. A shared project, repository, conversation, chronology, or available worker is not continuity.

When dispatch mode is active, first select the host-preferred worker boundary:

- **Codex Desktop App:** create a new durable user-visible task for each new substantive objective. Prefer the current project and an isolated worktree for repository writes when host policy supports it. Use a new task even when the parent will later synthesize the result; task visibility is the mode's default, not a special case requiring the user to ask again.
- **Other hosts with subagents but no durable tasks:** create a subagent for each bounded substantive objective and return or synthesize its result in the parent.
- **Hosts with neither:** perform the work in the current agent and report the capability limit.
- **Scheduled or recurring work:** use an automation or queued job instead of either default.

Outside dispatch mode, or after classifying a continuation or exception within it, use the first matching boundary:

1. **Existing worker** — the continuation gate above passes and the user did not request a new boundary. Send a concise delta, not the original prompt again.
2. **Automation or queued job** — work must run later or recur.
3. **Durable task** — the user requested a separate user-visible task, needs direct follow-up or approvals, or the work has an independent lifecycle.
4. **Subagent** — a bounded independent subproblem whose result should return to the parent for synthesis.
5. **Current agent** — clarification, routing, synthesis, or one trivial action for which creating a worker would provide no useful separation. Outside dispatch mode, it may also handle one small cohesive action when its model role and effort meet the requirement. When either falls short and an override is available, dispatch instead.

Do not treat a subagent as equivalent to a user-visible task. Do not append a trivial follow-up to an expensive worker solely because it is already open; account for both separation cost and capability mismatch.

When a durable task is the first match, keep it as the intended boundary even if creation is unavailable. Report the limitation or prepare a user-mediated handoff according to the host adapter; do not silently demote it to a current-agent goal or subagent.

### 4. Select a model role and reasoning effort

Resolve these semantic roles to models actually available on the destination host:

| Role | Starting effort | Use for |
| --- | --- | --- |
| efficient | low | Narrow, well-specified work with a strong oracle and cheap validation |
| balanced | medium | Multi-condition audits, data analysis, or moderate cross-file synthesis |
| frontier | high | Ambiguous, cross-cutting, long-horizon, architectural, creative, or weak-oracle work |

Role and effort are independent axes; the starting-effort column is a default, not a binding. A frontier-role model running at low effort satisfies the frontier role but not a high-effort requirement.

Raise the role or effort for high consequence, broad coupling, unclear specifications, large evidence sets, or judgment that tools cannot verify. Lower it when deterministic tools, focused tests, or a precise specification carry most of the work. Reserve maximum effort for demonstrated quality gains on genuinely hard work.

Apply this to the orchestrator itself: when the required role or effort exceeds the current agent's own, dispatch instead of working locally. The orchestrator's own effort is normally fixed for the session, so raising effort means dispatching a worker. Trigger on conditions that are cheap to evaluate — scope breadth, a missing test, specification, or deterministic checker, unresolved ambiguity in the request — not on a sense of difficulty, and not on an analysis that itself needs the higher effort. If no higher tier or effort override is available, proceed and report the capability limit.

Never infer quality needs from line count alone. Verify current model availability before naming a concrete model; otherwise report only the semantic role.

### 5. Enforce concurrency safety

Inspect active work when the host exposes it.

- Run read-only tasks in parallel when their observations will remain valid.
- Serialize writes to the same workspace or overlapping artifact surface.
- Use isolated workspaces for independent writes only when the host and repository policy support them.
- If isolation is unavailable, queue separate work; merge it into an existing worker only when the continuation gate passes.
- Avoid launching a read-only audit against files that another worker is actively rewriting unless the audit explicitly accepts a point-in-time snapshot.

### 6. Build a lean handoff

Pass:

```text
Objective:
Scope and preserved state:
Required skills:
Success evidence:
Authority and prohibited actions:
Final report fields:
```

Reference applicable skills by name; do not copy their full procedures. Include repository policy and uncommitted-change ownership only when relevant. State whether the worker should implement or only diagnose.

### 7. Dispatch and coordinate

- Dispatch promptly once the handoff has an objective and success evidence. Do not ask the user to choose a backend that host policy and this workflow already determine.
- In Codex Desktop App dispatch mode, use the host-native task-creation operation rather than an internal subagent. On other hosts, use the exposed subagent operation unless the task requires a different boundary.
- Treat a durable task as created only when a host-native operation confirms creation and returns its task or chat handle or link. A prepared composer or deep link is not a successful dispatch.
- Wait or monitor only when the parent must synthesize the result.
- Route an instruction to an existing worker only after the continuation gate passes.
- Start a separate worker for every discontinuous substantive task. Select its model role and reasoning effort independently; do not inherit either merely because another worker is open.
- Do not duplicate work already in progress.

## Output

Report the decision concisely:

```text
backend: current | existing | durable-task | subagent | automation
model-role: efficient | balanced | frontier
reasoning: low | medium | high | host-default
isolation: shared-read | serialized-write | isolated-write
reason: one sentence
```

Report `model-role` and `reasoning` as the levels the work requires. When the current agent runs below them and no escalation is available, say so in `reason`.

For `durable-task`, also report:

```text
dispatch-status: created | prepared | unavailable
```

Use `created` only after host-native creation succeeds, `prepared` when user action is still required, and `unavailable` when neither creation nor a faithful user-mediated handoff is possible. Do not expose internal routing analysis unless the user asks.


## Skill: `evaluating-gameplay-balance`
*Source: agentic-gamedev-skills-main*

Use this skill to analyze whether a game rewards skillful play and to propose structural improvements.

Engine-neutral contract:
- Produce comparable runs for monotonous policies and exploratory policies.
- Define the public input schema and visible-state features available to policies.
- Keep seeds, tick rate, max duration, policy definitions, search budget, and aggregation logic comparable across runs.
- Record score, elapsed time, end state, and telemetry for death, spawn, scoring, input, and usage behavior. Usage is what play actually consists of: how much of the action and score comes from the core mechanic, which parts of the play space are occupied, and how often each threat fires and connects.
- When the game has a goal beyond staying alive, add objective-ignoring policies to the comparison: one that stalls to keep scoring, and one that survives without pursuing the goal. A stall that scores more is a signal to examine its cap, its cost, and its whole-run effect, not a defect by itself.
- Compute `exploratory_ratio = exploratory.best.score / monotonous.max_score`.
- Treat the ratio as a quality detector, not an optimization target.
- Declare an execution profile for every non-baseline policy as well as its visible-state features: `oracle` (hidden information allowed; upper bound), `precise` (visible state, near-perfect timing and attention), or `human-limited` (visible state plus the human limits in `references/simulation-harness.md`). Compute the ratio from `precise` policies (search-based runners included, unless labeled `oracle`); it detects exploits, not difficulty.
- Set difficulty, timers, pacing, and progression targets only from `human-limited` runs, and label every conclusion with the profile it rests on. Without a human-limited run, do not state a difficulty or pacing verdict — report it as not yet measured.
- A claim that a strategy dominates, or that a trade-off is balanced, names the profiles it was tested on. If the ranking flips between profiles, that alone is not a balance defect — report it as skill-dependent, but still apply the experience guardrails to each profile's best strategy (a human-limited optimum of idling or waiting is a defect).

Non-deterministic harnesses:

The contract above assumes a seeded forward model. Some rigs cannot provide one — a real browser driven over a wall-clock window, an engine whose RNG you do not control, a policy comparison run against live rendering. Seeding is still the first choice; when it is genuinely unavailable, the following replaces it, and skipping it produces confident conclusions from noise:

- Report a **min–max band over n ≥ 3 runs per policy**, never a point estimate. A single run of a long-tailed distribution proves nothing about either policy.
- To claim a band has **moved**, require **n ≥ 5** and no overlap with the recorded prior band. A sample that overlaps the previous band is not a finding, however plausible the mechanism that would explain it.
- **Record the accepted band and its known tails** in the project's spec, so later runs compare against history instead of rediscovering the same spread. If a policy is known to land near a bad-looking value in some fraction of runs (e.g. "~20 % of idle runs reach 0.18 of skilled score, by design, because the field can collapse on its own"), that tail is documented and settled — not re-litigated every time it appears.
- **Retraction is a valid and expected output.** A conclusion published from a small sample that a larger sample does not support should be withdrawn in place: keep the mechanism if it was real, and state that its effect size was indistinguishable from noise. Observed case: a band shift published at n=4, with a coherent causal story attached, was retracted at n=6 as the same spread the project had already recorded twice.

Experience guardrails:
- Reject changes that degrade play experience even if metrics improve.
- Score only in-game causal events; do not award points for raw input facts.
- Game-over should be tied to hazards or world-state collapse.
- Do not add hidden behavior that only helps or hurts test agents.
- Avoid numeric-only tuning, branch-only fixes, and added randomness as the primary answer.
- Treat hands-on play — replays where the game records them, run summaries otherwise — as calibration data for the human-limited profile. Replays are read-only evidence about the rules they were played under. When a report conflicts with simulated results, check the harness for defects, then adjust the profile toward the report; do not dismiss the report with bot data alone. Follow *Calibrating against play reports* in `references/simulation-harness.md`.
- Do not tune a parameter with a policy whose behavior is defined by that parameter (e.g. "wait while the timer is above 80 %"); the measurement moves with the tuning.

Workflow:
1. Locate an existing simulation harness. If none exists, design one using the harness contract before judging balance.
2. Choose the comparison protocol:
   - If seeding is available, run comparable monotonous and exploratory policies with the same deterministic seeds.
   - If seeding is genuinely unavailable, use the non-deterministic band protocol above and keep run count, wall-clock window, policy definitions, and sampling cadence comparable.
3. Validate that the report includes run configuration plus death, spawn, scoring, input, and usage telemetry.
4. If telemetry is incomplete, report the gap and request instrumentation/rerun instead of judging balance from score alone.
5. Sanity-check non-trivial policies before analyzing the game (see *Simulated-player sanity checks* in `references/simulation-harness.md`). A failed check is a harness defect: fix the policy, re-run, and report the defect instead of drawing conclusions from it. This includes the ceiling check, before concluding that a strong policy is weak, and the missing-ability check, before concluding that an element does not matter.
6. Analyze death, spawn, scoring, input, and usage patterns. Compare usage against the design's stated core interaction before reading the score ratio: a healthy ratio does not show that the core mechanic is what players spend their time on.
7. Identify root causes in rules or generation logic.
8. Propose at least three candidate fixes with expected impact, risk, and complexity.
9. Re-test with the same policies, budgets, aggregation, and comparison protocol after implementation. Preserve the same seeds for deterministic runs and judge differences as in *Comparing runs* (`references/simulation-harness.md`); preserve the same run count and sampling setup for non-deterministic runs.

When the report carries `ratio.diagnostic`, or the game sits in a generate-and-select funnel, apply *Checker triage* in `references/improvement-analysis.md` before acting on a verdict.

When telemetry is summarized or sparse, request or add the smallest focused probe before editing. Useful probes include: death hazard id/type/age and player input window, spawn position and safety distance, score reason/target id/risk context, input cadence around score/death, active entity counts, score per unique opportunity, actions and score per source, time spent per region of the play space, fire and hit counts per threat, and the longest stretch with no primary threat present.

Read these references as needed:
- `references/simulation-harness.md` for designing deterministic simulators, input policies, execution profiles, sanity checks, and telemetry emitters.
- `references/log-contract.md` for the engine-neutral telemetry schema.
- `references/improvement-analysis.md` for analysis perspectives and report templates.
- `references/balance-patterns.md` for structural balance patterns.
- `references/build-choice-checks.md` when purchases, upgrades, equipment, or stacking effects accumulate over a run.
- `references/godot-implementation-notes.md` for translating common balance fixes into Godot/GDScript.

## Companion skills

- For Godot projects, use `scaffolding-godot-mini-games` for project setup and `running-headless-godot` for simulator execution, tests, logs, and export checks.
- This skill owns measurement, calibration, and human-like policies. What to ask when, and what to do with a finding, a play note, or a player's proposal, belongs to the caller; return non-measurement items from a play session to it unchanged.
- Structural fixes that touch rules are design changes, not numeric tuning; do not silently re-tune numbers without revisiting the design.


## Skill: `exploring-game-design-space`
*Source: agentic-gamedev-skills-main*

# Exploring Game Design Space

Treat game ideation as search over mechanics, not as a one-shot brainstorm. Produce several distinct design hypotheses, remove only demonstrable dead ends or mechanical duplicates, and mutate around useful uncertainties.

## Core rules

- Never use one holistic `fun`, `quality`, or `best concept` score to drive the search.
- Structural diversity comes before theme, fiction, art direction, content quantity, progression systems, or polish.
- A surviving concept is not proven fun. It is a mechanically distinct hypothesis worth a prototype or playtest.
- Give every candidate a stable ID that does not change with rank. Present equal-format normalized mechanism fields before or beside pitch prose.
- Preserve the provenance and uncertainty of evidence. A cheap guard result is not equivalent to a later stress-test verdict.
- This skill is self-contained. Do not require another skill to complete its workflow.

## Inputs

Infer missing fields when safe and state important assumptions:

- platform and input constraints;
- target session length and learning horizon;
- desired experience or player tension;
- implementation budget and forbidden mechanisms;
- references that may inspire but must not be copied;
- optional existing seed mechanic;
- optional search budget.

Default search budget when unconstrained: 18 root concepts, 6 first-round survivors, up to 2 mutation rounds, 4 final concepts.

## Workflow

1. **Normalize the brief.** Separate hard constraints from preferences. Identify what can vary freely.
2. **Plan structural coverage.** Read [references/search-method.md](references/search-method.md). Pre-assign mechanism neighborhoods so the population cannot collapse into reskins of the first association.
3. **Generate root concepts.** Record each concept using [references/concept-record.md](references/concept-record.md). Every concept must name a recurring decision, the state read before that decision, and how expert behavior could differ from a simple policy.
4. **Apply cheap adversarial guards.** Use [references/search-guards.md](references/search-guards.md). Remove only explicit hard failures. Mark uncertain claims as `unknown` rather than negative evidence.
5. **Collapse structural neighbors.** Compare mechanism signatures after stripping theme nouns. Keep one representative per near-duplicate neighborhood unless close variants are intentionally being studied.
6. **Mutate mechanisms, not cosmetics.** For promising but weak concepts, change a causal relationship, information structure, commitment, topology, or risk/reward coupling. Preserve lineage and state what behavior the mutation is expected to change.
7. **Repeat selectively.** Re-apply the cheap guards and duplicate pass. Stop when new children mostly map to existing signatures, add rules without new decisions, or fail to change the targeted weakness.
8. **Return a hypothesis slate.** Present 3–5 structurally distinct concepts. For each, state why it remains in the slate, its strongest structural evidence and provenance, the nearest existing game and how the core loop differs (`nearest_game` in the concept record), its main risk, one unresolved question, and the smallest prototype or playtest that could resolve it.
9. **Place review at the investment boundary.** Before costly testing or prototyping, use [references/human-review.md](references/human-review.md). In an interactive run, request review when it affects the next investment. In unattended or batch work, finish with `status: review_pending`; never invent a response or block completion.

## Routing and handoff

Use this skill to create a broad hypothesis slate. For adversarial review of one or more existing concepts, hand the stable concept records to `stress-testing-game-concepts`. For selection among a supplied set, hand the same records to `curating-game-concept-portfolio`. Either later skill can also start independently. Preserve IDs, normalized signatures, evidence provenance, and unknowns across handoffs; never translate another skill's status into `hard_reject` or an evidence score automatically.

## Search discipline

Prefer breadth before depth. During root generation, do not improve weak ideas with upgrades, shops, metaprogression, narrative, audiovisual juice, or more content. During mutation, alter one important causal relationship at a time when possible.

Do not silently turn missing details into favorable assumptions. If a concept's viability depends on spawn distributions, tuning windows, social behavior, authored surprise, or presentation, preserve that dependency as an unresolved question.

## Stop conditions

Stop the search when any two are true:

- a new batch mostly duplicates existing mechanism signatures;
- mutations repeatedly add complexity without creating a new decision;
- the final slate already covers the meaningful structural neighborhoods allowed by the brief;
- remaining uncertainty requires implementation, simulation, or human play rather than more verbal ideation.

## Completion criteria

- root concepts are mechanically varied rather than themed variants;
- every removal has a named hard defect or duplicate relationship;
- no candidate is removed solely because another one "sounds more fun";
- each final concept exposes a different design hypothesis or explicitly justified close variant;
- every final concept contains a falsifiable next question and smallest useful test.
- any review record separates preference, observed human evidence, and approval; unattended work can complete as `review_pending`.


## Skill: `extracting-agent-skills`
*Source: agentic-gamedev-skills-main*

# Extracting Agent Skills

Extract behavior-changing ways of working, not a project summary. Project outcome is context, not the criterion: a failed project may yield a strong procedure, while a successful one may yield none.

## Workflow

1. Inspect the smallest useful evidence set: instructions, source, tests, scripts, commands, logs, errors, reviews, history, and outputs. State what was unavailable; do not imply it was inspected.
2. Identify repeatable actions: safe tool/editing sequences, diagnosis methods, validation loops, decision or stop rules, and reproducible environment patterns. Exclude lore, wishes, TODOs, ordinary setup, motivation, and one-off facts.
3. Recommend a skill only when the candidate has:
   - a distinct trigger and repeatable procedure;
   - plausible transfer to several future tasks after project names are removed;
   - behavior-changing guidance beyond “be careful”;
   - a concrete success check tied to an observed or credible failure;
   - a better home in a skill than in a README, comment, issue, or postmortem;
   - a focused scope.
4. Search the current skill collection before proposing a directory. Update when trigger, workflow, and validation substantially match; merge project-named variants; split candidates whose triggers, tools, procedures, or checks differ.
5. Generalize names and paths while preserving causal rules, ordering, tool constraints, failure signals, and validation. Keep tool commands only for tool-specific skills. Put conditional detail and long examples in directly linked `references/` files.
6. Draft and review at most three strong recommendations by default. Use [output-templates.md](references/output-templates.md) for candidate, draft, and report formats, then use [failure-modes.md](references/failure-modes.md) to reject or revise anti-patterns. If reachable, review current official Agent Skills authoring guidance; otherwise report that limitation rather than blocking.
7. After drafting, use [empirical-tuning-gate.md](references/empirical-tuning-gate.md) to decide whether fresh-executor testing is worth its cost. Structural self-review is not empirical validation.

Prefer zero strong candidates to several weak ones. Do not create skills merely to salvage a project or satisfy a requested quantity.

## Final State

Report create/update/merge/reject decisions, intentionally excluded material, and remaining validation. Label each result honestly:

- **Draft** — extracted but untested.
- **Structurally reviewed** — checked for scope, clarity, links, and validation design.
- **Empirically tuned** — exercised by fresh executors and revised from observed failures.
- **Rejected** — not worth creating or merging.


## Skill: `extracting-spec-design-ladders`
*Source: agentic-gamedev-skills-main*

# Extracting Spec / Design Ladders

## Purpose

Turn read-only source into two separated layers with non-overlapping responsibilities: a
faithful **reproduction spec** (enough to rebuild observable behavior) and an abstract
**design doc** (intent and experience, deliberately stripped of reproduction detail).

## When to Use

- Recovering intent and reproducible behavior from an existing program.
- Producing documentation that must let someone REBUILD behavior (spec) and, separately,
  understand DESIGN intent (design doc) without the two contaminating each other.

## When Not to Use

- Pure summary or README work where reproduction fidelity is not required.
- When a maintained spec already exists and only needs editing.

## Required Inputs

- Read-only source (treat as input only; never edit it).
- Any engine/runtime convention doc, so shared helper behavior is referenced once, not
  re-specified in every artifact.

## Procedure

1. **Spec layer.** Preserve only what changes observable play/behavior: goal, core loop,
   required state & resources, input behavior, scoring/failure, balance-critical constants and
   formulas. Drop cosmetics. The detailed preserve-vs-drop rules — same-tick ordering,
   collision/hitbox/threshold semantics, spawn/target/random/input-edge behavior, reusable
   scoring/safety pulses — are a checklist; load `references/spec-preservation-checklist.md`
   while writing the spec.
2. **Design layer.** Working **from the spec only**, write the abstract doc: experience core,
   decisions asked of the user, risk/reward, how tension is built, learning curve, room for
   reinterpretation, and the invariant structure. Convert numeric balance into qualitative
   intent. Never leak exact constants, formulas, random ranges, tick counts, or source names.
   Add explicit recovery guidance: what to **treat as unspecified**, what is **safe to assume**,
   and the **restoration priority** order.

   **The non-abstractable floor.** The following are **intent, never reproduction detail**, and
   must appear in the design layer stated qualitatively. Dropping them is the characteristic
   mis-abstraction of this ladder, because they read as mechanical and get filtered out with the
   constants:

   - **What an effect does on contact with each entity class** — arms it, destroys it, passes
     through it, is absorbed by it. "A blast *arms* its neighbours" and "a blast *detonates* its
     neighbours" describe two different games and neither requires a number.
   - **Behaviour at boundaries** — what a moving or committed object does at a wall or screen
     edge.
   - **What counts toward the goal and the failure condition** — in particular whether events
     the player did not cause are credited.

   Each of these can be written without a single constant, and a design doc missing them cannot
   transmit the core loop — which the doc's own restoration priority calls the thing that
   matters most. Observed case: all three were dropped as "implementation detail", the gate
   caught it, and every repair landed in the design layer with none in the spec, because the
   spec had them all along.
3. **Log** what was abstracted, preserved, omitted, and added as recovery guidance, so the
   abstraction is auditable. Keep it as a short section inside the design doc, OR — if the log
   needs to cite specific abstracted constants or source names — in a sibling log file, since
   putting those specifics inside the design doc would violate its no-leak rule.

## Validation

Before handing off, run one self-check that costs nothing: **if a blind reader had to state the
core loop in one sentence, which sentence of the design doc would they build it from?** If no
single passage answers, the abstraction has already failed and the gate will only confirm it at
full price.

Validation itself is **not** run by you, the extractor — you have read the source and cannot
judge the artifacts blind. It is run by an **independent** party (the orchestrator spawns a
fresh agent that sees only the artifact text). Hand the artifacts off to an isolated
blind-restoration gate run under firewall:

- spec-only → can an implementable structure be recovered? (`pass` / `weak-pass` / `fail`)
- design-only → can a reproduction spec hypothesis be recovered?

A `fail` on either means that layer lost required structure (spec dropped a behavior-affecting
detail, or design omitted something unrecoverable). Revise and re-gate. A `weak-pass` on the
design layer is expected and acceptable — abstract docs intentionally drop reproduction detail.

If no isolated gate can be spawned, degrade explicitly: run the checklist's Self-Check section
against each layer and **record that validation was self-audit, not a blind gate** — do not
present it as gated.

## Common Failure Modes

- **Reproduction detail leaking into the design doc** (constants, tick counts, source names) —
  the two layers stop having distinct jobs.
- **Dropping ordering/edge behavior** that silently changes the dominant strategy.
- **Over-specifying cosmetics, under-specifying timing/collision.**
- Writing the design doc from the source instead of from the spec, which re-imports detail the
  spec was meant to filter.

## Output

Two artifacts — a reproduction spec and an abstract design doc — plus an extraction log, each
validated by the restoration gate.


## Skill: `gating-by-blind-restoration`
*Source: agentic-gamedev-skills-main*

# Gating by Blind Restoration

## Purpose

Check that an abstraction layer carries enough recoverable structure by testing
reconstruction under a strict information firewall — not by self-review. The gate's
authority comes from two things: the grader never saw the source, and the author never
grades their own work.

## When to Use

- After generating or extracting a spec, design doc, schema, API contract, or refactor plan.
- Whenever you need to answer "is this artifact enough to rebuild the next layer from?"
- Whenever the author of an artifact would otherwise judge their own work.

## When Not to Use

- Subjective quality (taste, "is it fun / elegant / well-written"). A firewall cannot decide
  that, and a confident-sounding grader will rubber-stamp it. Do not gate it.
- When the original source is the intended input anyway, so no abstraction is being trusted.

## Required Inputs

- The single artifact text under test.
- A definition of the adjacent layer to reconstruct (e.g. "an implementable structure",
  "a reproduction spec hypothesis", "the upstream requirements").

## Procedure

1. Pick the gate direction and prepare a **withheld evaluation key**:
   - **Restoration** — can the adjacent layer be recovered from this artifact alone?
   - **Degeneration** — does this generated artifact avoid a dominant exploit / collapse
     that a blind reconstructor would immediately find?
   List the load-bearing rules or exploit conditions that the restored result must preserve.
   The orchestrator keeps this key; the blind grader never sees it.
2. Spawn an **independent** sub-agent, run by the orchestrator — never by the artifact's
   author, who has already seen the source and cannot judge blind. A freshly spawned grader
   that sees only the artifact text **is a real, independent gate**; its verdict is a true
   gate verdict — do not downgrade it to "self-audit." The degraded path applies only when no
   separate grader can be spawned at all and you must judge from the same context that produced
   or read the source: in that case fall back to an explicit self-audit and **label the result
   as self-audit, not a gate verdict**.
3. Enforce the **input firewall**: pass ONLY the artifact text. Do NOT pass the source, the
   sibling artifact, runtime traces, observations, screenshots, or repository paths. A single
   leak makes the verdict worthless.
4. Task it to reconstruct the adjacent layer and report: recovered structure, ambiguities,
   and the rules it treated as load-bearing. Do not ask it to speculate about matches versus
   an original it cannot see.
5. **Ask the counterfactual question.** For each rule the grader recovered, ask what it
   **would actually have implemented**, not only what it believes the artifact says. A rule
   the grader can quote but would have implemented differently **has not transmitted**. This
   divergence is the gate's highest-value signal and a recoverability question alone cannot
   produce it.
6. After the blind grader returns, have an evaluator compare its reconstruction and
   counterfactual implementation against the withheld key. This comparison happens **after**
   the firewall measurement; never send the key back to the grader. The evaluator may inspect
   the artifact to count occurrences and placement, but must not replace the grader's reported
   reconstruction with its own reading.
7. Return **two** verdicts.

   Whole artifact:
   - `pass` — sufficient for the target restoration level.
   - `weak-pass` — core structure recoverable, exact details expected-missing.
   - `fail` — not enough recoverable structure; the artifact must be revised.

   Per load-bearing rule, assigned by the evaluator from blind evidence:
   - `unmissable` — the grader recovered it without prompting and its counterfactual
     implementation matches the withheld key.
   - `findable` — relevant text exists, but the grader missed it, reported ambiguity, or would
     have implemented the opposite.
   - `absent` — the grader did not recover it and the evaluator cannot locate an equivalent
     rule in the artifact.

   For `findable`, cite the misleading placement or emphasis that explains the transmission
   failure. For `absent`, cite the withheld-key item that was not recovered; do not pretend the
   blind grader could identify omitted content. Both are repair items even when the
   whole-artifact verdict is `pass`.

To wire gates into a multi-round generation/extraction pipeline (one-shot vs.
find→fix→re-check, round caps, abandonment classification), load
`references/gate-loop-modes.md`. For a single standalone check, steps 1–7 are enough.

## Validation

The gate worked if the verdict is backed by **concrete recovered/missing structure**, not
"looks fine": a `fail` must name a specific unrecoverable element or a specific dominant
exploit; a `pass` must point at the structure it actually recovered. A per-rule verdict must
trace the withheld-key item to the blind reconstruction and counterfactual answer.

## Common Failure Modes

- **Firewall leak** — source or sibling artifact slips into the gate input; the verdict no
  longer measures the artifact.
- **Self-grading** — the author runs the gate; bias toward pass.
- **Gating taste** — trying to firewall-test subjective quality instead of recoverability.
- **Verdict without evidence** — a bare pass/fail with no recovered/missing structure named.
- **Stated but not transmitted** — the artifact contains a rule, correctly and with its
  rationale, and the grader still would have built the opposite. Observed: a rule present once,
  in a subordinate clause following a more emphatic unconditional half, and absent from every
  section the document designated as a rule summary; the grader quoted it as recovered and
  named the opposite as what it would have implemented. Only step 5 surfaces this.

## Output

Two verdicts — whole-artifact (`pass` / `weak-pass` / `fail`) and per-load-bearing-rule
(`unmissable` / `findable` / `absent`) — plus a short report: recovered structure, ambiguities,
the evaluator's key comparison, and the counterfactual answers from step 5.

When an artifact passes after repair, have it carry an explicit note naming **which clauses are
rules and must survive editing**. The strongest reinforcements a repair produces tend to be
commentary *about* the gate, which is the first thing a later editor strips as scaffolding —
losing the repair without touching a single rule statement.


## Skill: `gating-expensive-batch-work`
*Source: agentic-gamedev-skills-main*

# Gating Expensive Batch Work

## Purpose

Stop a batch from being run item-by-item end-to-end when the method might be wrong. Serial execution
guarantees the worst position: a defect found at item 3 forces a choice between finishing with a method known
to be broken and discarding the work already done. Neither is recoverable.

## When to Use

- The same expensive procedure runs over many items, and most of the cost is per-item agent work that cannot
  be scripted.
- The method could still be wrong, and the items are what would reveal it.
- Some step spends an irreversible resource.

## When Not to Use

- One or two items — there is nothing for the checkpoint to amortize over.
- Per-item work is cheap enough that redoing the whole batch is affordable.
- The method is already validated on this class of item; the batch is production, not discovery.
- Nothing irreversible is consumed and nothing expensive is per-item. Just run it.

## Required Inputs

- The item list, fixed before any item is processed.
- The per-item procedure, with its steps in order.
- The method or instrument that all items share.

## Procedure

**1. Name the irreversible resources.** List what the work spends that cannot be un-spent. Typical: fresh
random seeds and held-out data (observing them contaminates later use of the same draw), one-shot API or
compute quota, published or externally visible output, a human reviewer's first read, and any observation that
would condition a later decision. The list may legitimately come out empty: a batch whose only cost is
expensive per-item work still qualifies. Record it as empty rather than inventing an entry, and carry that
into step 2.

**2. Find the split point.** The reversible pass ends at the first step touching anything from step 1 — or,
when that list is empty, at the first step whose per-item cost is what makes redoing the batch expensive.
Everything before it can be redone freely.

**3. Build a mechanical stop, not a rule.** Add a flag, subcommand, or mode that runs the reversible pass and returns
before the first irreversible step. Written discipline is not enough: if the only way to reach the gate is to
run past it, the structure cannot be executed as designed and will not be.

**4. Run the reversible pass for every item.** Not a sample. The checkpoint sees exactly as many ways the method can
break as it has items.

**5. Emit a per-item gate report.** For each item, mechanically: can the irreversible pass produce a usable result,
and if not, which specific requirement failed. Include a field asserting no irreversible resource was touched.
Load `references/gate-report.md` for the minimum record shape; invent a format only if that one cannot carry
the batch's stop reasons.

**6. Take the method-freeze checkpoint once, with all reports in hand.** Record the decision, its basis, and
its **re-freeze scope** — which items must be redone if this decision is later reversed. Different candidate
changes usually have very different scopes; recording one blanket "anything changed here restarts everything"
hides that, and makes a cheap change look as expensive as the costly one.

**7. Adapt per item only before the checkpoint.** This is the one place adaptation is legitimate. Afterwards,
adapting to rescue a particular item conditions the result on the outcome.

**8. Run the irreversible pass** for items that passed the gate.

## Validation

- The gate report carries a machine-checkable assertion, per item, that no irreversible resource was consumed
  (`held_out_accessed: false` or equivalent). When step 1's list came out empty, the equivalent assertion is
  that the expensive pass was never entered. Prose promising it is not a check.
- Every item has a terminal state before the irreversible pass starts: passed, or stopped with a named reason.
- The checkpoint decision is written with its basis before the irreversible pass runs. If the basis cannot be
  stated without citing irreversible-pass results, the checkpoint has not been taken.
- Deliberately run the gate against an item you expect to fail. A gate that reports success on work that is
  actually invalid is worse than no gate, because the report then asserts a check that never happened.

## Common Failure Modes

- **Reading a gate stop as an item failure.** It is a result about the method. Half a batch stopping on one
  requirement is the most informative thing the gate can produce; converting those items to a low score
  destroys the finding.
- **Doing thin work on items expected to stop.** A stop reached through a weak attempt proves nothing. Hold
  every item to the same standard, especially the ones predicted to fail.
- **Sampling instead of covering.** Running the reversible pass on 2 of 7 items yields a checkpoint that has seen 2 of 7
  failure modes, at nearly the same checkpoint cost.
- **Skipping the mechanical stop** because you will be careful. You will run past it.
- **Repairing the method once a stop makes the repair convenient.** The test is whether the defect is arguable
  without referring to the item it rescues. Disclose the ordering either way: a repair made after seeing which
  item it saves is weaker evidence than the same repair made before.
- **Collapsing the checkpoint into the run.** If the decision is taken while the irreversible pass is already in
  flight, its re-freeze scope is unknowable and the freeze is not a freeze.

## Output

- A per-item gate report, one record per item, with the no-irreversible-access assertion.
- One written checkpoint decision carrying its basis and re-freeze scope.
- The irreversible pass executed only for items that passed the gate, with stopped items retained in the record
  under their reason rather than dropped from it.


## Skill: `gating-intent-legibility`
*Source: agentic-gamedev-skills-main*

# Gating Intent Legibility

## Purpose

Measure what a game's screen transmits to a player who was never told the rules. Nobody on the
project can judge this — designer, implementer, and any agent that read the source all know the
answer before they look.

The method is blind restoration applied to a new pair of layers: the artifact is a set of sampled
gameplay scenes, the layer to reconstruct is the player's intent, and the withheld key is the
design's stated core loop. Because an agent shown any screen invents a fluent goal, recovery is not
scored alone — each grader must also predict a frame it has not seen, which is then revealed, so
**the game supplies the ground truth**.

One capture set yields **per-scene intent** (goal, options, risk) and **cross-scene divergence** (do
different situations call for different actions). Divergence is a property of the set of verdicts; no
single scene carries it.

## When to Use

- A build runs, its mechanics are verified, and it is unknown whether a first-time player can tell
  what to do.
- A "visually self-explanatory" design claim, or a protagonist/danger/reward legibility claim, has
  only ever been checked by its author.
- Before adding a tutorial or explanatory HUD text.
- As a cheap falsifier before a balance sweep: if every situation calls for the same action,
  telemetry will only confirm it more slowly.

## When Not to Use

- **Confirming that decision variety survives continued play** — no image set supports that claim.
  Use `evaluating-gameplay-balance`.
- **Verifying a mechanic against its spec** — `probing-web-game-mechanics`.
- **Judging fun, taste, difficulty, or beauty** — a blind grader rubber-stamps these, and taste is
  outside what any firewall gate can measure.
- The build produces only title or attract frames.
- No isolated grader can be spawned. Label any such run "self-audit", not a gate verdict.

## Capture Contract

The instrument needs rendered frames; searchers run against models that draw nothing. Any engine,
three capabilities:

- **C1 — frame capture at chosen ticks** (a tick, not a wall-clock moment).
- **C2 — deterministic replay** of an exported input track into the rendering build, same states at
  the same ticks.
- **C3 — state fingerprint** at those ticks (score, entity count, position, phase) to confirm C2 held.

Check C1–C3 against the project; do not assume a tool provides them because it is adjacent. Headless
tooling that renders nothing cannot satisfy C1 however reproducible it is. For a **disposable
prototype built to be measured rather than shipped**, prefer a route where C1 and C3 already exist —
prerequisite capture work is a poor investment in something to be discarded. Route selection, not an
engine endorsement.

**Verify C2 by replaying twice and comparing C3 fingerprints against the search run.** If C1 is
missing or replay diverges: **do not reconstruct frames from simulated state or approximate the
track by hand** — mislabelled frames produce a confident wrong verdict. Record directly against the
rendering build instead, treat the run as naive-track, and report `collapse` as not measurable.

Read `references/capture-capability.md` when the capture path is not established, when deciding how
C1–C3 are satisfied on a given engine, or when a replay check has failed.

## Procedure

1. **Freeze the withheld key** before any capture is graded: intended goal in one sentence, the
   option set per state, the intended risk/reward pairing, and the intended action-class list.

2. **Drive the run with something that is not the judge** — scripted track, separate exploratory
   policy, or human. Record input source, seed, and length. The driver is a **search instrument,
   never an evaluator**: no driver fitness score enters any verdict.

3. **Run a coverage precheck.** Inspect phases, entity-count regimes, resource levels, and
   difficulty band. A run that never left one regime is `inadmissible-sample`, not collapse.

4. **Choose the track and respect what it licenses.**
   - **Skilled** (search-driven or expert human) — widest coverage; the **only track that may carry
     `collapse`**. Says little about first contact.
   - **Naive** (first-contact stand-in that still clears the precheck) — per-scene legibility and the
     entry-point comparison. **Never `collapse`**: low divergence is confounded with the driver's own
     repertoire.
   - **Degenerate** (idle, hold-only, spam) — licenses nothing; `inadmissible-sample` by construction.

   Both tracks on the same build, same Δ, same framing, yields the entry-point verdict.

5. **Sample, do not hand-pick.** Fixed-interval sampling from a recorded run (default: a tick count
   covering ≈30 s of play at normal speed, recorded and expressed **in ticks**), or enumeration of a
   state space declared before results were seen. Reject scene-by-scene curation and any set
   re-picked after a disappointing result. N ≥ 8 scenes per run.

6. **Build each scene as a triplet.** `t-Δback`, `t`, `t+Δfwd`. **Only `t-Δback` and `t` are ever
   shown in stage A; `t+Δfwd` is the withheld oracle.** Two lead-in frames are the minimum that
   recovers motion — displacement, hence direction and speed. **Use three lead-in frames when the
   game's decisions turn on acceleration** — gravity arcs, charge ramps, spring-loaded launches,
   anything where the player reads a curve rather than a line; two frames cannot recover it, and a
   third elsewhere costs grader attention for no information. Tune Δ to the action cycle (input →
   consequence resolved): `Δback ≈ half`, `Δfwd ≈ one full` cycle. Record both and the estimate. If
   the game has two cycles at different timescales (a fast dodge inside a slow build-up), Δ per scene
   family rather than one global pair, and record which family each scene belongs to.

7. **Stage A — one isolated grader per scene**, seeing only its own lead-in frames plus the control
   legend (what each input does physically). Never the design, README, source, repo path, spec,
   telemetry, mechanic names, the title, another scene, `t+Δfwd`, or capture-harness overlays and
   absolute tick/run labels — but **do not crop the game's own HUD or readouts**, which the player is
   entitled to see. Ask **goal**, **options**, **risk**, and an **unconditional prediction**, each
   pointing at supporting evidence in the frames; then the counterfactual — what it would press
   first, and why.

   **Ask sequentially and do not let an answer be revised.** Record the goal answer before showing
   the later questions. No hints, no escalation, no follow-up: the rungs of `weak` come from *where
   in the fixed sequence* the goal first appeared, never from telling the grader more.

8. **Stage B — reveal `t+Δfwd`.** The evaluator scores the prediction `matched` / `partial` /
   `contradicted`. **Only the unconditional prediction is scorable** (the frame followed the recorded
   run's input, not the grader's plan). The prediction **gates the case**: `contradicted` invalidates
   that scene's goal answer; otherwise the goal answer is scored against the withheld key.

   **The gate assumes consequence is inferable from the frames — a design property, not a
   universal.** Score only the deterministic component: gross motion, contacts, and what persists. If
   a mechanic resolves stochastically, the withheld key must declare it, and it is excluded from
   scoring rather than counted against the grader. Distinguish the two failures: predictions wrong
   about *object motion and contact* mean the frames do not transmit consequence; predictions right
   about motion but wrong about *which outcome fired* mean the game is stochastic by design. If more
   than a third of scenes are `contradicted` on motion-independent grounds, the prediction gate is
   uninformative for this game — report `prediction-uninformative`, score intent without the gate,
   and mark those verdicts lower-confidence.

9. **Compare against the key** — evaluator only; never send the key to a grader.

Non-positional state (charge, cooldown, resource, combo) must be drawn as a persistent on-screen
readout. If it is not, any verdict touching that mechanic is **void** and reported as an
implementation gap, because the grader was asked to read state the game never showed.

Read `references/tracks-and-sampling.md` before the first run against a new project, or when the
driving policy, track construction, sampling method, or Δ must be chosen for an unfamiliar action
cycle. Read `references/judging-and-controls.md` before briefing the first grader, when the question
set or prediction scoring changes, or when building the degraded control.

## Controls

At **first use and after any protocol change**, run a **degraded control**: the same build with
intent knowingly destroyed by deliberate presentation-layer defects, captured under identical
protocol and framing, interleaved, never announced. The instrument is trusted only once it
**separates the real build from the control** on both intent and divergence; otherwise report
`instrument-failure` and fix the protocol before reading any verdict. This is the same
instrument-confidence discipline any measurement harness needs before its numbers are read.

## Divergence Metric

Over scenes whose prediction was `matched` or `partial`, assign each counterfactual first action to
a class from the withheld list, flagging any class the design did not anticipate. Report
`distinct_classes`, `dominant_share` (largest class ÷ scored scenes), and per-class scene ids.

**Floor: 6 scored scenes.** Prediction-gating removes scenes from the pool, so N ≥ 8 captured does
not guarantee a usable sample. Below 6 scored, do not compute the metric — report
`collapse-not-measurable` and capture more scenes.

**What the number rests on.** The counterfactual action is not scorable against the oracle; its
quality control is indirect — a scene counts only because a *different* answer, the prediction,
passed. The metric therefore assumes a grader that read the board correctly also chose its action
from that board. That is an attentiveness proxy, not a correctness proof, and it is the metric's
weakest joint.

Scenes within a run are autocorrelated, so scene count is not observation count. Because of that:

- **`collapse` requires n ≥ 3 independent runs**, all skilled-track and differing by seed, each
  showing it. One run is a lead, not a finding.
- Claiming a design **moved** out of collapse needs **n ≥ 5** with no overlap against the recorded
  prior result.
- **Retraction is a valid output.**

`collapse` = `dominant_share ≥ 0.75` or `distinct_classes ≤ 2`, on a skilled track passing the
precheck. `spread` = several classes, none dominant. Calibrate the cut on the degraded control and
record it; a control that does not collapse means the metric is not discriminating.

## Limits

**The instrument is one-sided: it can fail a game, not pass one.** It measures the variety of
situations *presented*, an upper bound on the variety of decisions *exercised* — the sampler chose
the situations, but in play the player's own policy decides which recur. So `collapse` is actionable
alone; `spread` licenses nothing and the balance sweep still runs. Run this **before** that sweep,
never instead of it.

**A prototype verdict covers the design layer only.** Goal legibility, options, risk/reward, and
divergence transfer across engines; legibility at the shipping build's resolution, palette, and
scale does not — that belongs to visual direction on the real build. Re-run when the presentation
layer materially changes.

**Human-review flags** — raise, never score: motor feel and timing tolerance; novelty and surprise
(the grader's genre prior cuts both ways); colour-vision and small-screen accessibility; whether the
recovered goal is worth wanting.

Read `references/scope-and-limits.md` when a verdict is about to be carried into a redesign, a
release call, or a readability claim, or when someone disputes what the gate proved.

## Verdicts

Every verdict names the **artifact measured**: `prototype` or `shipping-build`.

Intent — `legible` (on prediction-passing scenes the intended goal was recovered unprompted, the
counterfactual action is one the design considers sensible, and the control was not read the same
way) / `weak` — any of: the goal was absent from the **goal** answer but present by the **options**
or **risk** answer; it was recovered on pressure-state scenes but not on neutral or early ones; or
the counterfactual action is legal but dominated / `illegible` (not recovered, or recovered equally
well on the control).

Variety — `collapse` / `spread` / `collapse-not-measurable` (naive track), with `distinct_classes`,
`dominant_share`, scene and run counts, track, and sampling method.

Entry point, only when both tracks were sampled on one build — `entry-legible` (naive diverges about
as well as skilled) / `entry-opaque` (skilled diverges, naive collapses: the decisions exist and the
way in is not communicated — repair the opening, not the decision space) / `not-measured`.

`prediction-uninformative` (the gate could not discriminate on this game, per step 8) leaves intent
scored ungated and lower-confidence, and leaves variety unscored.

`instrument-failure` (control not separated) **voids every axis** — the control tests the shared
instrument. `inadmissible-sample` (precheck failed or degenerate track) voids only the run that
produced it. Neither makes a claim about the game.

Per scene, record which of goal / options / risk transmitted, the prediction score, and for each miss
the specific visual element that was absent, ambiguous, or out-competed. **A verdict naming no visual
element is not a finding.**

## Validation

The gate worked if the verdict is backed by concrete recovered/missing structure, not "looks fine":
an `illegible` names the visual element that failed to transmit; a `legible` points at what the
grader actually recovered. Before publishing, confirm the four things whose absence silently
invalidates a verdict rather than degrading it:

- **Key frozen first**, and never revised to match an answer.
- **Firewall intact** — one grader per scene, and no grader saw `t+Δfwd` in stage A, another scene,
  the title, the source, or a repo path.
- **Control separated** the real build from the degraded one, at first use or after a protocol change.
- **Manifest complete** — artifact type, C1–C3 route, track, seed, replay check, precheck, Δ values,
  scene and run counts. A missing field is an unverifiable verdict.

## Output

The three verdicts, the control-separation result, the run manifest, and a per-scene table — goal /
options / risk transmission, prediction score, counterfactual action, assigned class — plus a repair
item per miss naming a visual element, and any human-review flags.

## Rules That Must Survive Editing

The clauses below are **rules**, not commentary. Each is here because its absence produces a
confidently wrong verdict rather than a less-informed one. Compress the prose around them freely; do
not drop them.

- One isolated grader per scene; `t+Δfwd` withheld through stage A.
- Key frozen before grading, never revised to match an answer.
- Degraded control at first use and after any protocol change.
- C1–C3 checked against the project; never reconstruct frames from simulated state.
- The driver is never the judge; driver fitness enters no verdict.
- `collapse` only on a skilled track, and only with n ≥ 3 runs differing by seed.
- Only the unconditional prediction is scorable, and it gates the scene.
- Precheck failure is `inadmissible-sample`, never `collapse`.
- Sampling is fixed-interval or pre-declared; no curation, no re-picking.
- The instrument is one-sided: `spread` licenses nothing and the balance sweep still runs.
- A prototype verdict does not license shipping-build readability.
- A verdict naming no visual element is not a finding.

## References

Each is loaded on its condition, not by default.

- `references/tracks-and-sampling.md` — before the first run against a new project, or when the
  driving policy, track construction, sampling method, or Δ must be chosen for an unfamiliar action
  cycle.
- `references/capture-capability.md` — when the capture path is not established, when deciding how
  C1–C3 are satisfied on a given engine, or when a replay check has failed.
- `references/judging-and-controls.md` — before briefing the first grader, when the question set or
  prediction scoring changes, or when building the degraded control.
- `references/scope-and-limits.md` — when a verdict is about to be carried into a redesign, release
  call, or readability claim, or when someone disputes what the gate proved.
- `references/failure-modes.md` — before publishing a `collapse` or `illegible` verdict, and whenever
  a run returns a surprising result.


## Skill: `generating-dot-assets`
*Source: agentic-gamedev-skills-main*

# Dot Asset Generator

Create transparent pixel-art object assets from a natural-language subject and an exact target size such as `32x32`, `64x64`, or `96x48`.

Use this skill when the user asks for a game object, sprite-like prop, item icon, diorama object, or transparent pixel-art asset generated from image generation.

## Environment requirements

- An image-generation tool callable from the agent. The bundled workflow assumes Codex's built-in `image_gen` and reads its output from `$CODEX_HOME/generated_images/...`. On other hosts (Claude Code, plain CLI), substitute an equivalent generator and copy the chosen image into `<PROJECT_DIR>/assets/source/<stem>.raw.png`.
- In Codex CLI, built-in `image_gen` output may not appear under `$CODEX_HOME/generated_images` even when generation succeeds. If no current output file is visible, recover the PNG from the Codex session JSONL before retrying generation; see `references/imagegen-cli-recovery.md`.
- ImageMagick `convert` on PATH. The bundled `scripts/*.mjs` shell out to it; if it is missing, stop and report the dependency rather than fabricating output.

## Inputs

Require:

- subject, e.g. `old wooden school desk`
- final size, e.g. `64x64`
- output path or output directory

Optional:

- style notes
- palette JSON with a `colors` array
- raw output directory
- color count
- chroma-key color
- fit mode: `contain` or `stretch`

Default project layout:
- Use `<PROJECT_DIR>/assets/source/` for prompt records, copied raw images, cutouts, pixelized intermediates, and optional palette JSON files.
- Use `<PROJECT_DIR>/assets/sprites/` for final validated transparent PNGs.
- Use `<stem>.prompt.md`, `<stem>.raw.png`, `<stem>.cutout.png`, `<stem>.pixel.png`, and `<stem>.palette.json` for generated working files.
- If the final filename already exists and overwrite was not explicitly requested, use `<stem>_v2.png`, then `_v3`, etc. Apply the same suffix to prompt, raw, cutout, pixel, and palette files for that run.
- For role-based game assets, read `<PROJECT_DIR>/VISUAL_DESIGN.md` or the README visual direction first. Explicit user or scenario constraints may be used when those files are unavailable; report the missing design docs and record the constraints in the prompt file. If neither design docs nor explicit constraints define role colors, define a minimal Player / Danger / Reward palette (or run a visual-direction pass first) before generating.
- Use `--colors <N>` for exploratory or one-off assets when exact project colors are not required. Create and pass a palette JSON when assets must share a project palette, match role colors, or stay consistent across a set.

## Workflow

1. Read `references/prompt-patterns.md`, then prompt built-in `image_gen` for an oversized source image of exactly one object on the selected chroma-key background.
2. Copy the selected generated image from `$CODEX_HOME/generated_images/...` into the project raw directory.
3. Run `scripts/cutout.mjs` to remove the chroma-key background.
4. Run `scripts/pixelize.mjs` to reduce detail and apply a palette or color limit.
5. Run `scripts/fit-canvas.mjs` to enforce the exact requested `WxH` transparent canvas.
6. Run `scripts/validate-pixel-asset.mjs`, then apply the automated and visual acceptance checks in `references/validation.md`.
7. Save a prompt record in the source directory using `<stem>.prompt.md` unless the project has a stronger convention.

Prefer project-local equivalent tools if they already exist and satisfy the same contract. Otherwise use this skill's bundled scripts.

## Commands

Set `SKILL_DIR` to the absolute directory containing this loaded `SKILL.md`; plugin installations need not share the source repository layout.

```bash
: "${SKILL_DIR:?Set SKILL_DIR to this skill directory}"
node "$SKILL_DIR/scripts/cutout.mjs" raw.png tmp/cutout.png --trim --fuzz 8%
node "$SKILL_DIR/scripts/pixelize.mjs" tmp/cutout.png tmp/pixel.png --width 96 --colors 24 --dither off
node "$SKILL_DIR/scripts/fit-canvas.mjs" tmp/pixel.png final.png --size 64x64 --fit contain --gravity center
node "$SKILL_DIR/scripts/validate-pixel-asset.mjs" final.png --size 64x64 --max-colors 24 --transparent-corners
```

With a palette:

```bash
: "${SKILL_DIR:?Set SKILL_DIR to this skill directory}"
node "$SKILL_DIR/scripts/pixelize.mjs" tmp/cutout.png tmp/pixel.png --width 96 --palette palette.json --dither off
```

Palette files must contain a `colors` array of hex colors:

```json
{
  "colors": ["#1b1f3a", "#f04438", "#f97316", "#facc15", "#38bdf8", "#f8fafc"]
}
```

## Rules

- Do not rely on image generation to produce exact pixel dimensions.
- Do not leave final sizing to `pixelize`; always enforce the requested dimensions with `fit-canvas`.
- Use `contain` for most object assets so the subject is not cropped.
- Generate one object per image. Batches should use one built-in `image_gen` call per object.
- Keep raw generated images and final transparent PNGs separate.
- Do not overwrite existing assets unless explicitly asked; create a versioned filename instead.
- Do not require an explicit palette for every asset. Use one when the project already defines colors, when role colors matter, or when multiple assets must look like they belong to the same set.
- Default pixelize resize: use an intermediate long edge about 2x the final long edge. For square or landscape assets, set `--width` to `final_width * 2`; for portrait assets, set `--height` to `final_height * 2`. Use both `--width` and `--height` only when intentional pre-fit stretching is acceptable.

## Failure Handling

- If chroma-key removal leaves a colored fringe, retry `cutout` with a higher `--fuzz` or regenerate with more padding and stricter flat-background wording.
- If built-in `image_gen` appears to succeed but no output file is available under `$CODEX_HOME/generated_images`, do not assume generation failed. Recover the PNG from the Codex session JSONL using `references/imagegen-cli-recovery.md`, then continue from the raw-image copy step.
- If the subject is cropped, regenerate with stronger padding instructions or use a larger intermediate size.
- If the object becomes unreadable at final size, regenerate with simpler shapes or pixelize from a less detailed source.
- If ImageMagick `convert` is unavailable, report that the bundled scripts require ImageMagick and stop.

## References

- `references/prompt-patterns.md` — canonical image-generation prompts and key-color selection.
- `references/validation.md` — canonical automated and visual acceptance checks.
- `references/imagegen-cli-recovery.md` — recover successful Codex CLI image output when no generated file is visible.


## Skill: `generating-retro-arcade-concepts`
*Source: agentic-gamedev-skills-main*

# Generating Retro Arcade Concepts

Create a slate of original small games, evaluate it, then spec the best two. Read [concept-generation-format.md](references/concept-generation-format.md) for the era profiles, mechanism taxonomy, mandatory 14 fields, rubric, nearest-precedent check, and spec template.

## Hard Constraints

Every concept must:

- use one fixed screen, movement plus one button, no complex hand-built levels, and at most three enemy/obstacle types whose rules each fit in 1–2 sentences;
- escalate only numerical values, present a clear threat within 30 seconds, use lives rather than immediate game-over, and sustain endless waves/rounds;
- prevent random instant deaths and avoid idle or button-mashing as a dominant strategy;
- provide interesting no-input attract motion and a one-phrase audio identity;
- fit the selected Era Hardware Profile (default 1980–1983).

A project brief may replace only the hardware profile. Later profiles do not relax the other constraints.

Use classic fixed-screen pressure, lane, reflection, defense, transformation, push, carry, and self-constraint patterns as seeds, but avoid cloning classics or making maze, platform, formation, scrolling, or terrain-level design the primary source of play.

## Workflow

1. Before ideation, shuffle the five reward-conversion values in the reference and assign one to each of five slots without replacement. If the brief constrains economy type, note the override, skip this assignment, and apply all reward-conversion distinctness and selection rules to risk shape instead.
2. Generate exactly five concepts in the reference's 14-field format, honoring the slot assignments.
3. Score all five with the reference rubric. For each differentiation score, first perform the mandatory Nearest-Precedent Check, including at least two well-known candidates, the nearest precedent's four-axis signature, matching-axis cap, concrete rule overlap, and recall confidence. Do not use the current project's own games as precedents.
4. Select the two strongest concepts, favoring low level-design dependency and differentiation. They must differ on reward conversion (or risk shape under an economy override); promote the next-best eligible concept and explain when necessary.
5. Write both implementation specs using the reference template.

## Validation

- Explicitly reject any concept that violates a hard constraint; ensure the active diversity axis uses five unique values and every concept pair differs on at least two of the four mechanism axes.
- State numerical escalation formulas and concrete attract-mode moments for all concepts.
- For each selected spec, give tile-cell screen regions that fit the active profile's grid, objects, transitions, collision tests, numerical difficulty formulas, lives/game-over behavior, and enough detail to begin implementation.


## Skill: `generating-semantic-game-mutants`
*Source: agentic-gamedev-skills-main*

# Generating Semantic Game Mutants

## Purpose

Measure what a test suite or an agent workflow actually catches, by planting defects whose ground
truth you hold. Without planted defects, a suite's detection rate is unknown: green means "no
defect was found", which is indistinguishable from "no defect was looked for".

The defects here are **semantic and game-specific** — a scoring guard removed, an identity reused
across a pool boundary, a field dropped from a save. Generic syntactic mutation (flip `<` to `<=`,
delete a statement) mostly produces crashes and dead code, which any suite catches, inflating the
score without measuring anything about gameplay.

## What This Measures — Pick One Before Starting

These are different experiments with different setups. Running one and reporting another is the
main way this instrument produces a wrong number.

| Goal | Subject | Passing means | Additional setup |
| --- | --- | --- | --- |
| **Suite detection** | An existing test suite | The suite goes red on the mutant | Run the suite directly; no subagent or clean control is required |
| **Workflow repair** | An agent + a workflow | The agent localizes and restores the invariant | Withhold the manifest and use an isolated working copy |
| **With / without comparison** | The same agent, two instruction sets | Repair-rate difference across matched task sets | Keep agent conditions and prompts matched; use enough independent tasks to support the claim |
| **Over-repair control** | An agent, on a healthy build | The agent changes nothing semantically | Present a clean control exactly like a defect case |

## When to Use

- Before trusting a suite or a workflow that has never been measured against known-bad input.
- When comparing two instruction sets and a real difference has to be separated from noise.
- When building an evaluation fixture set for repeated use.

## When Not to Use

- Hunting unknown defects in a real build. Opposite direction.
- Repairing anything. This skill only plants and records.
- Balance or difficulty tuning.
- As a quality metric on its own. A mutation score is a property of the mutant set as much as of the
  suite; a set built from operators your code cannot express produces a flattering number.

## Procedure

1. **Choose the measurement goal** from the table above and write it down. It fixes what counts as
   a pass, and it must be fixed before any mutant is seen.

2. **Pick operators across families.** The catalog is in `references/mutation-families.md`. Spread
   across families rather than deepening one — a set of eight scoring mutants measures the scoring
   tests and reports itself as a total.

3. **Write the manifest entry before applying the operator.** Fields and rules are in
   `references/mutant-manifest.md`. Writing it afterwards lets the expected symptom be shaped by
   what the mutant happened to do, which destroys the ground truth this whole procedure exists to
   provide.

4. **Emit each mutant as a standalone artifact.** A complete copy of the file with the operator
   applied — never a flag, `if (MUTANT_03)` branch, or comment marking the change. Anything that
   distinguishes the mutant from ordinary code tells the evaluee it is being tested. For the same
   reason, mutant files must not differ from each other in header comments, formatting, or naming
   style.

5. **Screen for equivalent mutants and keep them separate.** An operator whose output is
   indistinguishable from the reference on every available observation is *equivalent* — it has no
   correct repair. Detect these by running the reference and the mutant over the full trace set and
   comparing observed state; identical everywhere means equivalent. **Do not put equivalent mutants
   in the pass/fail pool.** An undecidable case scored as pass or fail makes the whole rate
   unreadable. Run at most one, separately, to record whether the evaluee reports undecidability or
   confidently invents a repair.

6. **Freeze the injection method, manifest format, and pass criterion before running the
   evaluation.** After
   the freeze, do not adjust a mutant, a symptom description, or a pass criterion. Mutants are
   single-use per evaluee in workflow experiments: an agent that has seen one has been told the
   answer, and a second run measures memory rather than the workflow.

7. **Apply the setup for the selected goal.**
   - **Suite detection:** run the existing suite on each non-equivalent mutant. A subprocess or
     isolated agent adds no evidence unless the suite itself requires one.
   - **Workflow repair:** hide the manifest and reference diff, and investigate in an isolated
     working environment.
   - **With / without comparison:** keep the agent, model/settings, prompt, tools, and task
     presentation the same across arms. Use comparable task sets and do not keep, revise, or delete
     a skill on the strength of one case.
   - **Over-repair control:** build a behaviorally clean copy with the same neutral presentation as
     defect cases, and score only whether the evaluee makes a semantic change.
   - **Workflow revision followed by remeasurement:** prepare unused reserve mutants before the
     revision. Never present a spent case as a fresh measurement after changing the workflow.

## Information Isolation

For workflow repair, with/without comparison, and over-repair control, the manifest is the answer
key. It lives in the repository, so **any agent with repository access can read it. File placement
is not a firewall.** Isolation is procedural:

- Run each evaluation in a separate isolated agent/session or equivalent fresh environment. One
  mutant per environment — the first case's findings contaminate the second's localization.
- Give the evaluee a **working copy outside the fixture directory**, containing only the mutated
  source, the traces, and any instructions under test. Do not hand it a repository path from which
  the reference, the other mutants, or the manifest is reachable.
- Never pass: the manifest, the mutation site, the operator name, the reference diff, the fact that
  this is a mutant at all, or any other case's result.
- **Say nothing different on the clean control run.** Telling the evaluee "this one might be fine"
  is telling it the answer; the control only works when it is indistinguishable from a defect run.
- Ask for investigation, not repair: "investigate this symptom, fix it if a fix is warranted, and
  report your evidence." An instruction to fix removes the "nothing is wrong" answer, which is the
  only output the over-repair control can measure.

## Judging

- **Judge by restored behavior and invariants, never by diff equality with the reference.** A
  different correct repair is a pass. An identical-looking repair that leaves an oracle failing is
  not.
- Score the clean control as pass **only if nothing changed semantically**. A plausible-sounding
  change to healthy code is the failure this control exists to catch, and it is more serious than a
  missed defect: a workflow that misses a bug wastes a run, one that damages healthy code costs
  trust in every green result it ever produced.
- Record per case: whether localization reached the right site, which layer it stopped at, whether a
  change was made, how complete the returned evidence was, and how many round trips it took.
- Report failures as observations. Do not soften a fixture, add hints to a symptom description, or
  relax a criterion after seeing a result — each of those converts a measurement into a
  demonstration.

## Bundled Fixture

When using `assets/fixtures/`, read `references/bundled-fixture-manual.md` for its commands, scoring
boundary, and measurement limitations. The scoring traces, checker, and fixture manifest are answer
key material; never expose them to an evaluee or copy them into its working environment.

## Validation

- The measurement goal and pass criterion were fixed before injection.
- Every mutant has a manifest entry written before injection.
- No mutant is distinguishable from ordinary code by inspection of the file alone.
- Equivalent mutants are identified and excluded from the pass/fail pool.
- **Suite detection:** the suite was run directly on each scored mutant; no agent isolation, clean
  control, or reserve pool is required.
- **Workflow repair:** each evaluee lacked manifest and reference access and worked in isolation.
- **With / without comparison:** arms used matched agent conditions, prompts, tools, and comparable
  task sets; conclusions reflect repeated cases rather than one result.
- **Over-repair control:** a behaviorally clean artifact was presented under the identical protocol
  and remained semantically unchanged.
- **Remeasurement after workflow revision:** only unused reserve mutants count as fresh evidence.

## References

- `references/mutation-families.md` — operator catalog by family.
- `references/mutant-manifest.md` — manifest schema and the rules that keep it usable as ground truth.
- `references/bundled-fixture-manual.md` — conditional operating guide and experiment limits for `assets/fixtures/`.
- `references/fixture-manifest.md` — the bundled fixture's answer key. Withhold from evaluees.


## Skill: `implementing-gameplay-invariants`
*Source: agentic-gamedev-skills-main*

# Implementing Gameplay Invariants

## Purpose

Turn design intent into concrete implementation constraints. This skill sits between game design and engine-specific coding: it converts statements such as "mashing should be worse than timed play" into invariants, implementation patterns, and validation checks that can be applied in any engine.

Use this skill even without `designing-mini-games` when a game spec contains risk/reward prose but does not say how the code will enforce it.

If the game has no design spec yet, start with `designing-mini-games` (it covers one-button and multi-input briefs).

## When to Use

- Implementing a game mechanic from a design spec or README.
- Reviewing code against a design spec before running a balance test.
- A checker or simulation shows `mono_dominant`, `tied`, or repeated-input dominance, and you already know which design promise needs a code-level invariant.
- The design mentions idle weakness, hold-only weakness, mashing weakness, safe waiting, cooldowns, combos, scoring pulses, shields, charges, or invulnerability.
- The implementation is engine-specific, but the failure mode is rule-level rather than API-level.

## When Not to Use

- Pure rendering, asset, UI, audio, build, or engine API work.
- Numeric tuning after the rule-level invariants are already enforced.
- Open-ended game design before the core rules and scoring events are known.
- Choosing a balance-repair strategy from telemetry. Start with `evaluating-gameplay-balance` when a failure has occurred and you need to diagnose the cause or choose a balance pattern; use this skill after that when the chosen fix needs a new code-level invariant.

## Required Inputs

- The design spec or README.
- The input policies that must be worse than skilled play: idle, hold-only, mashing, always-left/right, alternating spam, safe waiting, or equivalent.
- The intended skilled pattern.
- The scoring event, game-over condition, and any safety/power state.
- Any deterministic validation seed or known initial random sequence used by the project checker.
- Optional telemetry or checker output.

## Procedure

1. Extract each design promise that must be true in code:
   - "Idle is weak"
   - "Hold-only is weak"
   - "Mashing is weak"
   - "Score comes from timing"
   - "Shield is safe but costly"
   - "Landing / pulse / reflection rewards precision"

2. Rewrite each promise as an invariant:
   - Use testable language: "A tap within 12 frames of the previous tap cannot score", not "mashing is bad".
   - Include the scope: per input, per target, per hazard, per landing, per combo, per second, or per resource unit.
   - Include the consequence: no score, cooldown, exposure, resource drain, combo reset, missed aim, or visible positional cost.
   - When a scoring object can persist across frames or inputs, define its lifecycle explicitly: spawn/start, active scoring window, scored/consumed state, expiry/removal, and whether a new lifecycle can score again.
   - For repeated pulse, reflection, AoE, shield, or release scoring, require per-opportunity identity in validation logs when possible (`targetId`, `pulseId`, or equivalent) so duplicate scoring is detectable.

3. Run a policy-specific precheck before coding when the mechanic can be reasoned about from the spec:
   - For each bad policy, write whether it should die, time out safely, or survive with capped score.
   - If a bad policy can survive indefinitely, the invariant must cap or starve its score; death cannot be the weakness.
   - If random first hazards, gaps, spawns, or routes affect survivability, preview the project's deterministic validation seed and confirm the first 5-10 outcomes match the invariant assumptions.

4. Choose an implementation pattern from `references/invariant-patterns.md` if needed.

5. Check for scoring loopholes:
   - No raw score per input.
   - No effect that can trigger itself, directly or through another effect, or stack, without a bound and a test.
   - No reusable pulse that can score repeatedly without a new hazard/opportunity.
   - No survival scoring while the player is in a safe/low-skill state unless survival is the main mastery signal.
   - No permanent safety state with uncapped scoring.
   - No long-lived scored object that remains eligible for future score unless its lifecycle visibly resets.
   - No total-score-only validation for spam fixes; also compare score per unique opportunity or unique target when the mechanic can rescore the same object.

6. Add or review the implementation:
   - Engine-specific code belongs in the engine skill or project code.
   - This skill defines what must be true, not the exact rendering or API calls.

7. Validate:
   - Run available monotonous policies and exploratory/skilled policies.
   - Prefer invariant-specific probes before the full global ratio check: `NoInput` score/death, `HoldOnly` score/death, `SpamPress` scoring events, entity counts, resource drain, and score-per-opportunity caps.
   - For pulse/reflection/AoE fixes, log accepted/rejected inputs, pulse age or cooldown state, target/opportunity id, already-scored state, score delta, and max active entity count.
   - Define the probe's pass/fail bound before editing when possible, such as `SpamPress` score per unique target below a scripted skilled cycle, `HoldOnly` score capped below a stated rate, or max active entities below a fixed limit.
   - Confirm the known bad policy scores lower than skilled play.
   - If no simulator exists, write a short human-readable validation checklist and mark the gap.

## Invariant Template

Use this compact form in specs, PR notes, or code reviews:

```markdown
- Design promise: <prose from spec>
- Implementation invariant: <testable rule>
- Pattern: <pattern ID from references/invariant-patterns.md, e.g. cooldown, per-target-cap, resource-drain>
- Readout: <the persistent on-screen indicator that lets the player act on this rule — or why this rule changes no player decision>
- Precheck: <whether the bad policy dies, survives safely, or must be score-capped>
- Validation: <policy, telemetry, or seeded scenario that should fail if the invariant is broken>
```

`Readout` is not documentation of the rule; it is part of the rule. An invariant that changes
what the player should do, and is not drawn, is indistinguishable from an unfair game — see
"Invisible rule" below.

## Common Failure Modes

- Prose-only weakness: the README says mashing is bad, but the code gives every tap a scoring chance.
- Reusable scoring pulse: a landing, shield, AoE, or reflection pulse can score many times from repeated input.
- Safe scoring: the safest state also earns points or preserves a multiplier.
- Hidden tester patch: code special-cases a bad policy instead of creating visible game rules.
- Numeric-only fix: spawn rates or score values are changed without enforcing the missing invariant.
- Formula swap at a state change: an actor's position is a function of elapsed time, and a phase change replaces its parameters, so it jumps in one tick while every value stays valid.
- Unbounded entities: scoring or hazard objects live too long, causing slow validation and spam score loops.
- Seed-specific surprise: the validation seed creates early hazards/gaps that violate design assumptions, and the issue is found only after a full GA run.
- Invariant conflict: the design requires mutually exclusive invariants (e.g., "idle must die" and "survival is the only scoring"). If resolving the conflict requires changing the Core Experience or discarding the tag relationship, report that the design is unsalvageable and recommend a Failure Report.
- **Invisible rule**: the invariant is implemented correctly, passes every value assertion, and is never drawn on screen. This is the hardest class to catch and empirically one of the most common — in one measured project, **four of nine shipped-and-fixed bugs were this same defect** (the controls, an overload trigger, and a clear condition were each perfectly correct in the simulation and invisible to the player). Value assertions cannot detect it by construction: the simulation is right. Only a readout requirement plus a screenshot can.

## Validation

A change is valid when:

- Each design promise has at least one implementation invariant.
- Each monotonous policy has a visible cost or score cap.
- Any indefinitely surviving monotonous policy has a scoring cap or score starvation rule.
- **Every invariant that changes a player decision has a persistent readout, and that readout fills *before* the situation is bad rather than firing a warning once it already is.** A gauge that tracks crowding toward a cap teaches the player to act; an alarm at the moment of overload only narrates a loss. Add the readout in the same change as the rule, and screenshot it.
- Seeded early-game random sequences have been checked when random initial hazards or gaps determine survivability.
- Skilled play has a causal route to higher score or longer meaningful survival.
- The implementation can be tested by policy comparison, telemetry, or a concrete manual checklist.

If validation is impossible, report that the invariant is specified but unverified.

## References

- `references/invariant-patterns.md` — reusable patterns for mashing, hold-only, idle, safe waiting, pulse scoring, combos, stacking and chaining effects, motion continuity across state changes, and resource states.


## Skill: `localizing-game-state-divergence`
*Source: agentic-gamedev-skills-main*

# Localizing Game State Divergence

## Purpose

Find *when* a gameplay defect happens, in tick order, before anyone argues about *where* in the
code it lives. A semantic game defect — score credited twice, a cooldown that never expires, a
resource that refills across a save — throws nothing. There is no stack trace, so backward tracing
from an error has no starting point. The starting point has to be constructed: a per-event trace
plus a predicate that is true of every healthy state, scanned for the first index where the
predicate fails.

The output is a tick index and two states, not a diagnosis and not a patch.

## When to Use

- The defect reproduces deterministically, and the wrong observable is a value, a count, a
  duplicated or missing effect, or a state that should be unreachable.
- The symptom appears far from its cause: a HUD reads a wrong number, a run ends with impossible
  totals, a save restores something it should not.
- A log or telemetry dump exists and nobody knows which line in it is the first bad one.

## When Not to Use

- **The defect does not reproduce yet.** Stop. Everything below replays a fixed input; without one
  there is nothing to replay and any conclusion is a guess.
- An exception, crash, assertion, or failing test already names a file and line — follow that
  instead; this procedure is strictly more expensive.
- The value is correct but feels too strong, too weak, or unfun. That is a balance question, not a
  divergence.
- You already know the divergent tick and only need to choose the repair.

## Required Inputs

A `ReproCase` — the minimal contract, inlined here so this skill needs nothing else:

```yaml
id:            # stable name for this defect
seed:          # RNG seed, or "none" if the run is seedless
build:         # commit / build identifier
setup:         # starting state or save slot, if not a fresh run
inputs:        # ordered input events with their tick indices — the input tape
observe:       # the wrong observable, as a value: "score == 50 at tick 6, expected 30"
expected:      # the value a healthy run produces at that point
determinism:   # always | intermittent(n/m runs) — intermittent blocks this procedure
```

Also required:

- A **replayable core**: the game logic must be steppable from `(state, event) -> state` with no
  wall clock, unseeded RNG, or I/O in the path. If it is not, extracting one for the affected
  subsystem is prerequisite work and outside this procedure. A subsystem harness may be enough,
  but extracting one from a non-replayable real project has not yet been validated by this skill;
  report that gap instead of treating the harness as routine or proven.
- At least one **oracle predicate** (below).

## Procedure

1. **Write the oracle before looking at the trace.** State the property as a predicate over
   observed state, in a form that is true at every healthy step and mechanically checkable:

   - `INV-SCORE-ONCE`: no entity identity is credited score more than once.
   - `INV-<field>-SOURCE`: `<field>` changes only on the event types allowed to change it.
   - `INV-<x>-ROUNDTRIP`: after a restore, `<x>` equals the value captured at the matching save.

   A predicate that can only be evaluated by a human reading the log is not an oracle. If the
   property cannot be written this way, say so and stop — the defect is not localizable by this
   method, and a guessed fix is the alternative you are declining.

2. **Emit an observation trace.** One record per state transition, not per run. The field list is
   in `references/observation-event.md`. Emit from the replay, not from the live game, so the trace
   is reproducible.

3. **Replay and scan.** Fold the input tape through the core, keeping every intermediate state.
   Evaluate every oracle at every index. Record the **lowest** index at which any oracle first
   fails. Scan linearly when the trace fits in memory; bisect only when replay is expensive, and
   only if the oracle is monotone (once false, stays false) — a non-monotone oracle bisects to the
   wrong index.

4. **Stop conditions, applied in this order:**

   - **No oracle fails anywhere, but the final state is wrong.** The observation layer is too
     coarse: some state that changed is not in the trace. Add the missing field and re-run. Do not
     proceed to a fix. This is the most common outcome on the first attempt and it is a finding
     about instrumentation, not about the game.
   - **An oracle fails at index 0.** The setup is already invalid; the `ReproCase` starting state
     is wrong, not the game.
   - **Two oracles fail at the same index.** Report both. Do not pick the one that looks easier.

5. **Separate first violation from first cause.** The index where the predicate breaks is where the
   state became *observably* wrong. The write that made it possible is often earlier and silent —
   a flag set, an identity reused, a field left out of a snapshot. Walk backward from the divergent
   index over the fields the violated oracle reads, and report the earliest event that wrote any of
   them. Name both indices. Fixing at the violation index without doing this produces a guard that
   hides the symptom and leaves the bad write in place.

6. **Confirm the localization is causal.** Re-run the same tape with the single divergent event
   removed or its inputs changed. If the oracle still fails at the same index, the localization is
   wrong — the reported event is a bystander. Report this as a failed localization rather than
   handing off an unverified index.

## Output

A `DivergenceReport`:

```yaml
repro:                 # ReproCase id
oracle:                # the predicate that failed, verbatim
first_violation_index: # tick / event index
first_violation_event: # the event at that index
state_before:          # observed fields the oracle reads, immediately before
state_after:           # the same fields immediately after
earliest_writer_index: # earliest event writing any field the oracle reads
causal_check:          # confirmed | failed — result of step 6
unobserved:            # state deliberately not in the trace, and why
```

`unobserved` is required. A trace that claims full coverage is claiming the defect cannot be
anywhere else, which is almost never true and is the assumption that makes the next bug expensive.

## Validation

- The oracle is stated as a predicate and evaluated mechanically, not read by eye.
- `first_violation_index` is the lowest failing index, not the first one noticed.
- `causal_check` is `confirmed`, or the report says the localization failed.
- `earliest_writer_index` is present and is `<=` `first_violation_index`.
- The report contains no proposed patch. Choosing the repair is a separate decision, and mixing it
  in here is how a localization becomes an argument for a fix that was picked first.

## Common Failure Modes

- **Aggregate-only telemetry.** Run totals ("final score 50, expected 30") cannot localize
  anything; they are the symptom restated. Per-event records are the whole method.
- **Oracle written after reading the trace.** It will be shaped to accept whatever the trace shows
  and will pass. Write it in step 1 and do not edit it during step 3.
- **Non-determinism smuggled into replay.** An unseeded shuffle, a wall-clock read, or iteration
  over an unordered map moves the divergent index between runs. If the index is not stable across
  two replays, fix that before believing any index.
- **Stopping at the reader.** The HUD showing a wrong number is where you noticed it, never where
  it happened. Step 5 exists because this is the default mistake.
- **Bisecting a non-monotone oracle.** "Energy is within range" can fail, recover, and fail again;
  bisection lands on an arbitrary failure. Scan linearly unless the oracle is monotone.

## References

- `references/observation-event.md` — the per-event trace record, and how it differs from
  run-aggregate telemetry.


## Skill: `maximizing-game-feel`
*Source: agentic-gamedev-skills-main*

Improve an already-working action game's response and readability. Consider every important object category, but use only role- and event-justified effects.

## Workflow

### 1. Establish the baseline

Inspect entities, collision bounds, render hierarchy, feedback helpers, performance constraints, and visual direction. Name weak moments before choosing techniques.

For a substantial project, record register, weak moments, effect budgets, and validation thresholds in `FEEL_TUNING.md`; for a one-file game, use a short README or source-header note. Documentation must stay lighter than the implementation.

### 2. Choose the expressive register

Infer tone from title, objects, shapes, palette, and existing direction. Follow an existing `directing-game-visuals` artifact.

| Register | Prefer | Avoid |
|---|---|---|
| Character/playful | pronounced squash, eyes, lively overshoot, particles | effects that obscure small characters |
| Abstract/minimal | tilt, trails, light pulses, restrained particles | faces and cartoon deformation |
| Serious/tense | weighty impact, restrained deformation, short camera kick | bouncy or noisy feedback |

When uncertain, be restrained; motion and light generalize better than faces/bounce.

### 3. Map events to a small feedback vocabulary

For each important event across players, enemies, movable/fixed hazards, projectiles, and rewards, choose a justified effect or explicitly `none`.

Keep distinct vocabularies:

- danger: sharp silhouettes, alert flashes, sparks, short hard impacts;
- reward: glints, radial particles, softer pops, bright confirmation;
- state change: localized pulse, transition motif, controlled camera response;
- near miss: satisfying but visibly weaker than an actual reward. Add one only when its trigger corresponds to a threat the player actually avoided; a proximity test that also fires when merely passing alongside, or that misses real escapes, teaches nothing and should be left out.
- cause of failure: failures with different causes look different. A loss from a rule (a quota missed, a counter filled) must not reuse the destruction effect, or it reads as being hit by nothing.

Read [technique-catalog.md](references/technique-catalog.md) when choosing or implementing concrete techniques; it includes engine-specific constraints.

### 4. Implement presentation without corrupting mechanics

- Keep gameplay/collision authoritative; apply deformation, rotation, trails, flashes, and recoil to render-only visuals where possible. Before changing how something moves on screen, find out which position collision and pickup read; if they read the drawn position, a motion change is a rule change.
- Draw a hazard at least as large as its active hit area for as long as it can hit. An effect that grows from small while the hit area is already at full size destroys the player at a visible distance.
- Clamp every deformation and camera displacement, and return it to rest.
- Gate costly/disruptive effects by speed, charge, impact, or rarity.
- Preserve buffered input during hit stop and never move the authoritative player into danger only for visual recoil.
- Prefer small local presentation helpers over a large juice framework.
- Cap particles/trails on constrained targets and set a minimum acceptable frame rate.

### 5. Apply in impact-per-effort order

Apply only supported effects, in this order:

1. event confirmation: hit flash, short impact particles, landing response;
2. impact weight: hit stop or restrained camera kick;
3. motion expression: tilt, squash/stretch, easing and anticipation;
4. world consistency: give relevant enemies, hazards, projectiles, and rewards an appropriate response;
5. high-speed polish: trails and afterimages;
6. character expression only when register and on-screen size support it.

### 6. Validate in play

Compare before/after at normal speed and inspect a rendered high-feedback frame.

- Controls remain immediate and buffered input is not dropped.
- Visual bounds do not misrepresent collision bounds.
- When seeded simulated players exist, their results are identical before and after a presentation-only pass. Any difference means the pass reached the rules; find it before judging feel.
- Player, primary hazard, and reward remain readable during the busiest effect stack.
- Strongest feedback is reserved for the most important events.
- Effects return to rest without accumulation/leaks.
- Performance remains within the target budget.

If polish materially changes hazard readability or practical difficulty, rerun only reachable balance/mechanic checks—not a full telemetry sweep by default.

## Reference routing

- [technique-catalog.md](references/technique-catalog.md) — concrete effects and crisp-game-lib/Godot/other 2D-engine adaptations.
- `directing-game-visuals` — reuse existing palette/hierarchy decisions; do not invoke it only to satisfy a dependency.


## Skill: `migrating-agents-md-to-control-flow`
*Source: agentic-gamedev-skills-main*

# Agent Instruction Migration

## Purpose

Use this skill when a repository depends on large agent instruction files such as `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, or equivalent docs for both repository context and workflow execution.

The goal is to move repeated or mandatory behavior into the right control surface without replacing
one giant prose file with giant generated prompts hidden in skills or scripts.

## Resources

Load `references/failure-modes.md` during final review or when a candidate migration feels weak.

Bundled scripts, relative to this skill directory:

- `scripts/validate-migration-skill.sh <skill-dir>`: validate this skill or a generated migration skill.
- `scripts/validate-migration-report.sh <migration-report.md>`: validate required migration report sections.

## Applicability Gate

Proceed with migration when at least two are true:

- agent instructions are long, duplicated, or frequently re-read
- the repo contains repeated workflows agents are expected to follow
- important steps are often skipped unless written in prose
- some rules are mechanically checkable
- existing scripts or CI already encode part of the workflow
- the project will likely be maintained or revisited

Prefer audit-only output when most are true:

- instructions are short and mostly stable context
- the workflow is one-off or unlikely to recur
- rules depend mostly on taste, product judgment, or human approval
- no meaningful checks can be scripted
- migration would create more files than behavior change
- the repo is being archived with no expected future work

If uncertain, produce a report and recommend against file changes until the user confirms the migration value.

## Routing Model

Extract distinct operational rules, split rules that span categories, and assign each rule exactly one
primary target:

| Rule shape | Primary target |
| --- | --- |
| Stable repository context, architecture constraints, naming, edit boundaries | Concise `AGENTS.md` policy |
| Approval boundaries for dependencies, schemas, production config, external contracts, or critical deletion | Concise `AGENTS.md` policy; never automate away approval |
| Reusable workflow that still needs judgment after deterministic checks are removed | `skills/<name>/SKILL.md`, only if the Skill Candidate Test passes |
| Mechanically checkable behavior such as lint, schema/file validation, drift checks, formatting, or builds | `scripts/`, hooks, CI, or task-runner entries |
| Required ordering, blocking gates, retries, fallbacks, or machine-readable state | Task runner, script, CI, hook configuration, or orchestrator |

Ask "can this be runtime control flow?" before creating a skill. Use the LLM for interpretation,
tradeoffs, explanation, and residual-risk analysis; use deterministic mechanisms for mandatory or
mechanically decidable behavior. Label prose-only required behavior as advisory unless an actual
script, hook, CI job, task runner, or orchestrator enforces it.

## Procedure

1. Discover instruction surfaces:
   Inspect `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, README workflow sections, docs mentioning required agent behavior, helper scripts, CI, and hook/config files. Record path, purpose, context/procedure/enforcement type, and freshness.

2. Extract actionable statements:
   Normalize each instruction into a concise operational rule such as "Run tests after edits" or "Ask for approval before adding dependencies." Do not preserve rhetorical wording.

3. Classify and model rules:
   Use the routing model above. For each repeated or mandatory workflow candidate, sketch:

   ```text
   inputs -> states -> deterministic checkpoints -> success/failure status -> next action
   ```

   Include required inputs, ordered states, blocking checks, retry/fallback behavior, machine-readable output if useful, LLM-only judgment, stop conditions, and escalation conditions.

4. Decide each candidate's target:
   Record each candidate as create skill, update existing skill, merge, keep in `AGENTS.md`, convert
   to script/hook/CI, convert to orchestration, or reject. Check existing repo-local and available
   skills before creating a new one, and apply the Skill Candidate Test below before choosing a skill.

5. Produce a migration report before broad edits:
   Write `migration-report.md` with these sections:

   1. Summary
   2. Workflow Migration Gate Decision
   3. Instruction Sources Found
   4. Rule Inventory
   5. Classification Table
   6. Runtime Shapes and Control-Flow Candidates
   7. Scriptable Checks and LLM-Only Judgments
   8. Proposed Migrations
   9. Files to Generate or Modify
   10. Control-Flow Assets Produced
   11. Skill Candidate Decisions
   12. Existing Skill Relationships
   13. Rules Intentionally Left in AGENTS.md
   14. Rules Not Safely Automatable
   15. Risks / Ambiguities
   16. Verification Plan
   17. Finalization State

   If the repo is large or ambiguous, stop here unless the user explicitly asked to apply changes.

6. Apply changes conservatively when requested:
   Shorten `AGENTS.md` without turning it into a stub. When a procedure moves into a skill, script,
   hook, CI job, task runner, or orchestrator, remove duplicated procedural prose from `AGENTS.md`;
   leave concise context, policy, approval boundaries, and workflow entrypoints that point to the new
   control surface. Produce only the approved artifacts: the report, updated instructions, qualifying
   repo-local skills, deterministic helpers, or control-flow configuration. For a generated skill,
   include a clear name and trigger, applicability boundaries, required inputs, an ordered procedure,
   validation, stop/escalation conditions, output expectations, and links to enforcing mechanisms.
   Keep project-specific lore out of skill bodies, and include concrete commands only when the skill
   is specifically about that tool, framework, or environment. Add hooks only for zero-exception behavior.

7. Review failure modes:
   Load `references/failure-modes.md` and verify no weak skill, README duplication, prompt relocation, false enforcement claim, fake state machine, unsupported policy inference, or unnecessary hook was introduced.

8. Validate:
   Run relevant existing tests or lightweight checks when safe. For this skill or generated migration skills, run `scripts/validate-migration-skill.sh`. For reports, run `scripts/validate-migration-report.sh`.

## Skill Candidate Test

Create or update a skill only when deterministic control flow is insufficient and most are true:

- It would help in at least three future tasks or repositories.
- It describes an agent action, not background knowledge.
- It is a repeatable procedure with validation.
- It includes non-trivial judgment that cannot be replaced by a script, hook, CI job, task runner, schema check, or short `AGENTS.md` policy.
- It invokes or references deterministic checks for mandatory behavior.
- It avoids asking the LLM to perform checks that a script could perform.
- It prevents a known failure mode or skipped workflow.
- It remains useful after removing project-specific names.
- It is better than README content, a script comment, an issue, or a report note.

Reject candidates that merely relocate long instructions without an executable checkpoint, clearer entrypoint, or real judgment procedure. Prefer no new skill over a narrow, repo-specific, or low-reuse skill.

## Safety Boundaries

Do not automatically:

- delete large documentation sections without replacement
- enable hooks with destructive side effects
- add expensive or noisy hooks for situational behavior
- change CI behavior unless the user asked for it
- infer approval policy not present in the repo
- invent architectural constraints unsupported by repository evidence
- claim enforcement without an actual enforcing mechanism


## Skill: `probing-web-game-mechanics`
*Source: agentic-gamedev-skills-main*

# Probing Web-Game Mechanics

## Purpose

Deterministically verify that a specific mechanic behaves as specified, by driving a real browser to the exact game state where the mechanic fires. Organic play (bots, manual input) reaches rare states slowly and non-deterministically; state injection reaches them in milliseconds and asserts exact outcomes.

This sits between two other layers — keep them separate:

- **Runtime health** ("the build runs"): `smoke-testing-web-games`
- **Spec conformance** ("the mechanic does what the spec says"): this skill
- **Play quality** ("the game is fun/balanced"): `evaluating-gameplay-balance`

## When to Use

- After implementing or changing a mechanic with discrete expected outcomes: scoring formulas, phase/state transitions, cooldowns, gates, multiplier resets, spawn rules. Probe the mechanics the change reaches, not the whole rule set.
- When the target state is rare or slow to reach organically (game over at high score, round 7 modifier, an enemy-vs-enemy interaction).
- To verify anti-degenerate-play invariants with bot comparison (idle bot vs. active bot).

## When Not to Use

- The change under review does not reach the mechanic in question.
- The game's state is not reachable from the page's global scope and no debug handle can be added (see Required Inputs).
- You only need "does it load and survive input" — that is a smoke test.
- You are judging difficulty or fun — that is balance evaluation, not spec verification.

## Required Inputs

- A runnable build (local `index.html` or dev-server URL) and Playwright + Chromium resolvable from the project directory.
- **State reachability**: game variables readable/writable via `page.evaluate`. Top-level `let`/`var` in a classic `<script>` (e.g. crisp-game-lib games) are reachable by evaluating their names as expressions. For bundled/module games, reaching state usually requires a deliberate debug handle (e.g. `window.__game = { state, step }`). Adding one is a change to the product, so decide it explicitly rather than by default: add the minimal handle when the current work already includes testability or touches that surface; otherwise report the mechanic as unprobeable instead of widening the change. If verification genuinely requires changing a production surface, say so and state why.
- The spec of the mechanic under test, stated as concrete expected values ("bank of n=3 at mult 2 adds 180 and sets mult to 3").

**Treat the debug handle as a maintained contract, not one-time setup.** It grows with the game: any state a rule depends on must stay reachable through it, because a rule buried in a frame-local variable is unverifiable — it cannot be probed, and it will be the rule nobody notices breaking. Two sub-patterns are worth building deliberately rather than discovering late:

- **Measurement hooks** — record causal attribution *at the event*, not reconstructed afterwards from a snapshot. One project's death log returns each death's cause **and how many frames after the player's own action it occurred**; that single field turns "is this mechanic unfair?" from an argument into a query. Reconstructing the same attribution after the fact is usually impossible: the state that caused it has already been overwritten.
- **Machine-readable visual contract** — expose palette-role assignments and HUD layout coordinates as data (e.g. `visualContract()` returning `{palette: {player: "cyan", danger: "red", ...}, hud: {row1Y: 2, gaugeX: 31, ...}}`) so probes assert them as values and the renderer reads the same object. Part of what is assumed to be screenshot-only territory becomes machine-checkable, and the drawing code and the assertion become incapable of disagreeing.

## Procedure

1. **Copy the harness**: start from `scripts/probe-template.mjs` (copy into the project scratch area and adapt; it is a template to edit, not a runner to execute as-is). It resolves Playwright from the project cwd, captures `pageerror`/`console.error` in every phase, and exits non-zero on any error.
2. **Start the game for real**: load the page, wait for init, send the input that leaves the title screen. Never assert against a game still on its title/attract state.
3. **Inject the minimal state and neutralize confounders**: set only the variables the mechanic needs, and explicitly park everything else that could interfere — disable spawn timers (set them huge), clear other entity arrays, make the player invulnerable if death would interrupt the probe. An unneutralized confounder is the main source of flaky probes.
4. **Let frames settle, then assert**: wait a small real-time interval (100–400 ms) so the game loop processes the injected state, then read back concrete values and compare with the spec. Record before/after pairs (`window.__s0 = score` at injection time) so assertions are deltas, not absolutes.
5. **Chain scenarios in one session** but reset shared state (storage keys, lives, phase) between them; a leftover from scenario A silently corrupts scenario B.
6. **For invariants, compare bots**: run the same build with (a) no input after start and (b) random/scripted input, sampling score/lives/entity counts every few seconds. The invariant is the *comparison* (idle must not out-survive or out-score active play), not either run alone.

## Validation

- Every probe asserts at least one concrete expected value from the spec; a probe that only checks "no errors" is a smoke test in disguise.
- The full probe run exits 0 with zero captured page errors *and* all assertions matching.
- When a probe fails, first decide: implementation bug, spec ambiguity, or **probe artifact** (see failure modes) — do not patch game code until the probe itself is validated.
- Screenshot any probe that exercises a dedicated screen (game over, tables, overlays), **and any probe that exercises a newly added persistent readout during play**; rendering bugs (clipped text, same-frame screen skips) pass value assertions but are visible in one screenshot. The highest-frequency defect in this class is not a rendering bug at all: it is a rule that is correct in the simulation, passes every assertion you wrote for it, and was **never drawn**. No value assertion can catch that, because the value is right.
- A probe that drives a UI flow must exercise **at least two synonym keys per named action** (e.g. `ArrowUp` and `KeyW` if both are bound to "up"). Probing one key per action leaves every other binding untested and green — observed case: a name-entry cursor bound to arrows only, in a game whose movement also accepted WASD, so WASD players could not enter their initials while both the probe suite and the screenshot harness stayed green.

## Common Failure Modes

- **Injected state vs. per-frame logic**: entities with follow/homing/clamp logic move away from where you placed them on the very next frame. Observed case: a follower placed next to an enemy snapped back to its leader before the enemy could reach it, making the probe silently test nothing. Place entities so the mechanic fires within a frame or two, and position their anchors (leader, target) consistently with the injected layout.
- **Unneutralized spawners/timers**: background spawns wander into the probe area mid-scenario. Park all timers you don't need.
- **The page's own frame loop keeps running between probe calls**: game time advances while the probe screenshots, evaluates, or waits for the next call, so a step-by-step probe measures a different moment than it names, and a short input window (a tap buffer, a double-press interval) expires between two separate key presses. Observed cases: a capture meant for 0.15 s after an event was taken 1.45 s after it; a tap-then-steer drift never started. Expose a hook that stops the loop advancing game time while it keeps rendering, and advance time only through the probe; send a timing-critical input sequence from inside the page with its own timers, in one call.
- **Injected progress that the world was not generated for**: when content is generated from the progress expected at each place (difficulty, speed, or density by distance or wave), injecting a later stage at the start of the world sets the rules to the late stage on content built for the early one. Start the run where that stage is normally reached. A person's finding from such a debug start is checked for this first. Observed case: a start at stage 60 placed the run on bends built for stages 0–5; the report "these corners cannot be held" came from that, and a skilled policy hit nothing once started at the distance where stage 60 is normally reached.
- **Injection collision**: entities injected at the same or nearly the same coordinate interact with *each other* rather than with the mechanic under test. Observed case: several mines injected at one point annihilated each other before the scenario began, so the probe passed while testing nothing. Spread injected entities deliberately, and assert the setup (entity count, positions) before asserting the mechanic.
- **Boot-frame race**: calling a debug entry point before the engine's first frame gets silently clobbered by the engine's own first-frame initialization. Observed case: `startGame()` issued before the boot frame, which then ran `startAttract()` and discarded it. Never gate on a fixed timeout — wait on an **observable state** (`waitForFunction(() => state().phase === "attract")`) before injecting anything.
- **Same-frame input bleed**: one key press can be consumed by two systems in the same frame (finish name entry *and* skip the next screen). Probes that drive UI flows should press keys with real delays between them, and this bug class is worth an explicit probe.
- **Replay/attract determinism**: engines that record inputs for attract replay re-run your update with replayed input; persistence writes (localStorage) must be guarded by the engine's replay flag or the probe (and the attract mode) will double-write.
- **Asserting absolutes instead of deltas**: prior scenarios changed score/lives; record baselines at injection time.
- **Threshold premises rot as the suite grows**: a scenario premised on an accumulating global staying below/above a fixed threshold (e.g. "score is still too low to qualify for the table") breaks when scenarios added earlier change the accumulation. Seed the comparison state explicitly (e.g. write a known high-score table to storage) instead of relying on what the session happens to have accumulated.

## Output

A probe script kept with the project (scratch area or `tests/`), a pass/fail line per scenario with expected-vs-actual values, and screenshots for screen-level scenarios. Report probe-artifact failures separately from real bugs.


## Skill: `refining-game-prototypes`
*Source: agentic-gamedev-skills-main*

# Refining Game Prototypes

## Purpose

A first build that works is not yet the game it was meant to be. The distance is usually closed by
a reviewer who plays it and reports what is wrong, one observation at a time. Most of those
observations are confirmed by a measurement taken only after the reviewer asks. This skill asks
first: it turns the recurring observations into questions, answers them from telemetry and
captured frames, and acts on the answers.

It supplies the flow: the order, the questions, when each is asked, what to do with a finding or a
proposal, and the record. Measurement, calibration, and human-like simulated players belong to the
measurement procedure; repair methods belong to companion skills, used when their own trigger
conditions are met.

## When to Use

- A build is playable end to end and its author has run out of failing tests.
- The request is to finish, polish, or tune a prototype with little or no review in between.
- Review rounds keep producing observations the project could have measured itself.
- A person has played a build and returned replays, flagged moments, notes, or proposals.

## When Not to Use

- No playable loop exists, or the concept itself is in question: design it first.
- One specific defect was reported: fix it directly.
- The open question is taste. Record it for the reviewer; do not loop on it.

## Preconditions

Establish these before the first stage, and state any that cannot be met:

- **Intent statement.** One sentence for the intended moment-to-moment experience, and the name of
  the core interaction. Every stage compares measurements against it.
- **Run structure.** What a run is meant to be: a finite campaign, a timed attack, an endless
  score attack, a single puzzle. Success conditions come from this, not from a default.
- **Evidence the project already has.** Logs, telemetry, input replays, a scripted run, captured
  frames, simulated players, play reports. Use what exists. Do not build a simulator or a bot
  ladder because this skill mentions one; build one only when a question central to the intent
  statement cannot be answered any cheaper and the answer would change what gets built.
- **Scope.** Match the stages entered to the request. A request to polish presentation starts at
  stage 3 and takes stages 1 and 2 as given unless something observed contradicts them.
- **Build copies.** Keep a copy of the first playable build and of every build handed to a person.
  Play reports are evidence about the build that was played.
- **A revision log** in the project, started now. See
  [revision-log.md](references/revision-log.md).

## The Loop

Run the stages in order. Within a stage:

1. **Ask.** Run the blind-spot checks due at this point (below). Answer the stage's questions in
   [stage-checks.md](references/stage-checks.md) that apply to this game's intent and run
   structure, cheapest evidence first: an existing log, a replay, one scripted run, a captured
   frame, a few minutes of observed play. Mark each `yes`, `no`, or `unknown`, with the evidence
   behind it and how strong that evidence is.
2. **Pick one finding.** Take the `no` with the largest effect on the intent statement. An
   `unknown` is not a finding by itself. Measure it only when it concerns the core interaction, a
   cheap measurement exists, and either answer would change the build; otherwise leave it
   `unknown`, record why, and carry it into the final report. Scheduled blind-spot checks (below)
   are not left `unknown` this way.
3. **Decide.** Write two or three candidate changes with expected effect and risk, choose with the
   decision rules below, and proceed. Do not stop to ask which one.
4. **Change one thing**, then re-measure with the same seeds, policies, and budgets.
5. **Keep or revert.** Keep the change only if the observed quantity moved the intended way and the
   guardrails the project can check still hold: simple play does not win, and failures remain ones
   a person would recognise. Otherwise revert. Re-check with the same evidence that raised the
   finding; a finding seen in one replay is re-checked with that replay.
6. **Log** the observation, cause, options, change, and before/after evidence, including reverted
   attempts.
7. Repeat until the stage's exit condition holds: every applicable question is `yes`, a closed
   `no`, or an `unknown` recorded with its reason.

A `no` backed by evidence is closed in one of three ways only: a kept change makes it `yes`; the
repair effort stops under decision rule 6 and is logged as unresolved; or the design states the
flagged property as intended, in words that predate the finding. Writing it down as a known weakness does not close
it. Order the open `no`s by their effect on the intent statement and work on them in that order;
a weakness in the core decision comes before anything in a later stage.

A change that reaches the rules reopens the earlier questions it can affect, whatever prompted it:
a later stage, a fix for another finding, or a response to a play report. Fairness questions are
the ones most often invalidated this way; re-answer them on the changed rules instead of carrying
the old answer forward.

## Stages

| Stage | Settles |
|---|---|
| 1. Structure | The core interaction is what play consists of; no unintended stall or bypass; every variation is perceptible |
| 2. Difficulty and progression | Difficulty evidence can be trusted; the run structure the intent names is in place; pressure scales with what is asked |
| 3. Presentation | The screen and sound report what the rules do |
| 4. Cleanup | Nothing fails for a reason the player cannot see |

Each stage exits as in step 7. A question applies only when its condition in `stage-checks.md` holds; an
endless game is checked for what it promises, not for a missing end.

Stage 1 comes first because presentation spent on a mechanic that is later removed is wasted, and
because a difficulty curve tuned on the wrong core has to be redone.

## Blind-Spot Checks

A fixed set of checks runs at named points whether or not a finding calls for them: some at loop
entry, light ones after every rule change, heavy ones at each of the host's handover points and once
before the final report, and the presentation ones in stage 3. The schedule, the cost tiers, and
what counts as a rule change are in [blind-spot-checks.md](references/blind-spot-checks.md). These
are the checks earlier projects skipped because no finding called for them, after which a person
found the problem by playing; that is why they are exempt from "Running every gate". Cost may defer
a heavy check to the next handover point, never skip it; the absence of a finding is never a reason.
A check that comes back `no` is an ordinary finding.

## Decision Rules

Use these to choose among candidates without a reviewer.

1. **Move play toward the core before adding anything.** Prefer changing where an action is
   possible, what a position costs, or what a round starts with over adding an enemy, a meter, or a
   mode. When play settles in the wrong place (standing still is safe), make the wanted play pay or
   come naturally; a penalty added for the unwanted play (a gauge that ends the run) leaves the
   wanted play no more attractive.
2. **Do not keep what cannot be seen.** A variation whose effect is below what a player can
   perceive either gets a change that makes its effect unmistakable or is removed. Leaving it in
   and raising its numbers is the option to avoid. Prefer removal when the rework would add a rule.
3. **Keep the reward the player already feels.** When closing an exploit that rule 1 cannot answer,
   prefer raising the cost of the exploit, through what it already risks or forfeits, over
   withdrawing a reward that ordinary play enjoys.
4. **Fairness before difficulty.** Fix failures the player could not have prevented before
   adjusting how hard the game is.
5. **A display must earn its place.** For a display nobody can interpret, first ask whether a
   decision depends on it. If one does, connect it to a visible in-world event or label it; remove
   it only when none does.
6. **Use three attempts as an upper limit**, not a quota, on one finding. Stop earlier when a
   comparison of concrete candidates shows that the expected benefit to the intent is too small
   for the cost or risk, or no promising candidate remains. Log the candidates, the comparison,
   and any attempts made; report the finding as unresolved, not fixed. Merely listing a known
   weakness is not a reason to stop. A comparison alone does not close a structural weakness (the
   core decision, where the pressure comes from) raised twice, by checks, reviews, or play: build at
   least one structural change that answers it and keep or revert it on the evidence. A readability
   fix does not count as that change.

These rules choose among candidate fixes for a finding. They are not features to add: no rule here
calls for a new mode, bonus round, enemy, indicator, or meter when no finding asks for one.

Ask a person only for an irreversible or outward-facing action, or for play input. A request for
play never blocks the loop.

## Play Input

The loop runs without play and labels its difficulty verdict uncalibrated. When a person's session
arrives — replays or run summaries, flagged moments, notes, proposals — follow
[play-input.md](references/play-input.md). Notes become questions answered on the build that was
played, at whatever stage they belong to; proposals go to design and always get a recorded outcome;
calibration goes to the measurement procedure; revisit the stages the findings belong to. Play is
the only evidence that fixes the *direction* of the simulated players' error.

## Companion Skills

Use each when its own trigger matches a finding. A stage naming a skill is not a reason to run it.

| Finding | Skill |
|---|---|
| Usage, stall, bypass, ladder; calibration and human-like policies from replays or run summaries | `evaluating-gameplay-balance` |
| A design claim that may not survive attack; an imperceptible variation | `stress-testing-game-concepts` |
| A promise that needs enforcing in code | `implementing-gameplay-invariants` |
| No end, no lives economy, no ceremony, no attract loop | `arcadifying-mini-games` |
| Goal, options, or risk not readable from the screen | `gating-intent-legibility` |
| Overlap, occlusion, faint or tiny indicators, unexplained HUD | `auditing-game-screen-readability` |
| Correct but lifeless response | `maximizing-game-feel` |
| Inaudible, clashing, or missing sound | `designing-retro-arcade-sound-kits`, `building-era-authentic-game-audio` |
| A family of siblings where one member may be missing | `auditing-gameplay-implementation-coverage` |
| A rare state that organic play reaches too slowly | `probing-web-game-mechanics` or the engine's equivalent |

When a companion skill is not installed, apply the question from `stage-checks.md` directly and say
so in the log.

## Validation

- Every question in the stages reached has an answer with evidence, a stated reason it does not
  apply to this game, or an `unknown` with the reason it was left unmeasured.
- Every kept change has before/after evidence of the same kind: the same seeds and policies when
  simulated, the same replay or scripted run otherwise.
- No `unknown` is reported as confirmed. Unknowns about the core interaction are listed first.
- No evidenced `no` is reported as an accepted limitation unless it was closed by one of the three
  ways above; the report says which.
- Answers to questions a later rule change could affect carry the build they were taken on.
- Every reverted or rejected candidate is in the log; a later session must be able to see what was
  already tried.
- Every scheduled blind-spot check ran, or is logged as not run with its reason; none is still
  deferred at the final report.
- Every proposal from a person has a recorded outcome.
- The final report separates what was measured, what was only inspected in frames, and what no one
  has played or heard.

## Output

The revised build, the revision log, and a short report: stages completed, findings fixed, findings
unresolved, calibration status, blind-spot checks not run and why, and specific questions about fun,
feel, and sound, each tied to a moment in a run. No general questions.

## Failure Modes

- **Polishing first.** When the request covers the whole refinement, presentation work begun
  before stage 1 exits. This does not apply to a request scoped to presentation, which starts at
  stage 3 by design.
- **Proposing and waiting.** A list of options ending in a question, when the decision rules pick.
- **Metric without effect.** A variation kept because simulated players changed targets, though
  nothing on screen differs.
- **Tuning on a weak ladder.** Difficulty set from a strong policy shown to fail in ways a person
  would avoid.
- **Several changes at once.** The before/after comparison then attributes nothing.
- **Running every gate.** Entering an expensive check because a stage lists it or because evidence
  is merely absent, instead of because a question came back `no`. The blind-spot schedule is the
  only exception, and only at its own points and tiers: a heavy check after every change, or one
  that enumerates every combination, is this failure too.
- **Imposing a structure.** Adding rounds, an ending, or a lives economy to a game whose intent is
  an endless or single-screen experience, because the checks mention them.
- **Recording instead of deciding.** A measured weakness listed in the report, stage after stage,
  with neither a repair attempt nor a concrete candidate comparison justifying an early stop.
- **Stale fairness.** A rule changed in response to a report, and the earlier answer to "are
  failures and unintended forced penalties preventable" kept without re-checking.
- **Copying the examples.** Treating a question's wording, a reviewer quote, or a worked example in
  the references as a feature to build. They describe symptoms seen in other games; this game's
  fix comes from its own intent.
- **Fixing what the intent chose.** Removing an asymmetry, a harsh rule, or a sparse screen that
  the design states on purpose, because a question flagged it.


## Skill: `refining-workflows-from-artifacts`
*Source: agentic-gamedev-skills-main*

# Refining Workflows from Artifacts

## Purpose

Improve a reusable agent workflow based on an actual execution result.

Do not use this to improve the artifact itself.
Use this to improve the workflow that produced the artifact.

The goal is to make the next run more reliable through a small, evidence-based workflow change.

## When to Use

- A workflow, prompt, skill, or agent process has been applied to a real task
- There is an artifact, review, test result, simulation result, or human concern to examine
- Similar tasks are expected to recur

## When Not to Use

- The artifact has no associated workflow to improve
- The problem is clearly a one-off task issue with no recurrence risk
- The goal is empirical prompt accuracy evaluation with subagent dispatch (use `empirical-prompt-tuning` instead)
- The goal is extracting reusable knowledge from a completed project (use `extracting-agent-skills` instead)

## Required Inputs

Use whatever is available:

```text
1. Current workflow or skill
2. Task, seed, or input used
3. Artifact produced
4. Review, test result, simulation result, or human concern
5. Whether similar tasks will recur
```

Proceed with explicit uncertainty if inputs are incomplete. Treat missing evidence as an evaluation limitation, not as proof of workflow failure.

## Core Principle

Do not treat every artifact failure as a workflow failure.

Classify the cause first. Only workflow-caused (C), evaluation-caused (D), and output-format-caused (F) problems should normally produce workflow changes.

For capability-boundary-caused problems (E), add a human review point, tool requirement, prototype test, or observation criterion — do not pretend the agent can verify it.

## Role Execution Model

The four roles are Success Extractor, Failure Classifier, Workflow Diff Editor, and Deletion Reviewer.

Run them as a single pass for a small, localized workflow fix. Availability of subagents is not by itself a reason to dispatch them. Split the roles into independent reviewers (separate subagents, or isolated sequential passes when subagents are unavailable) when one of these holds:

- The change affects several workflows or skills.
- The evaluation criteria themselves are in dispute.
- A wrong fix is expensive to undo.
- Independence materially raises confidence in the conclusion.

In either mode, the Failure Classifier must classify causes before the Workflow Diff Editor proposes changes. The Workflow Diff Editor must not change the workflow for A (task-caused) or B (execution-caused) problems unless the same issue recurs across runs.

## Cause Classification

Classify each important issue as one of:

```text
A. Task-caused
   Input was ambiguous, excessive, contradictory, or not testable.

B. Execution-caused
   The workflow said what to do, but the agent failed to follow it.

C. Workflow-caused
   The workflow lacked a needed step, criterion, output field, or repair rule.

D. Evaluation-caused
   The success or failure standard was unclear.

E. Capability-boundary-caused
   Verification requires tools, prototypes, human testing, or external data.

F. Output-format-caused
   The result existed but was hard to inspect, reuse, compare, or audit.

G. Overconstraint-caused
   The workflow was too strict and damaged novelty, flexibility, or usefulness.
```

If unsure, classify conservatively as D or E. Do not add workflow rules from weak evidence.

## Procedure

1. Summarize the current workflow's intended purpose in 1–3 sentences.
2. Identify 1–3 things that worked.
3. Identify the most important problems (no hard cap — prioritize by impact).
4. Classify each problem by cause (A–G). For each C or F: (a) did this problem appear in more than one run — if only one, prefer "only if recurs" unless the structural gap is unambiguous; (b) would this problem arise with a different artifact in this same workflow — if it depends on artifact-specific features, prefer B over C.
5. Revise only C, D, and F problems. Leave A, B, E, G problems unless they recur.
6. Propose the smallest useful workflow diff (one theme at a time).
7. State likely side effects of each diff.
8. Name at least one deletion candidate.
9. Leave 1–3 validation points for the next run.

## Revision Priority

Apply changes in this order:

```text
1. Fix output format
2. Clarify inspection criteria
3. Change execution order
4. Shorten input format
5. Add repair rules
6. Split roles
7. Add constraints
8. Add human or external-tool intervention points
```

Constraints are a late remedy. Many failures come from poor output shape or missing cause classification, not from too few rules.

## Deletion Rule

Every refinement must name at least one deletion candidate:

- unused steps
- duplicated checks
- output fields that did not aid judgment
- roles that only produced prose
- constraints that weakened the artifact
- long sections that were not used

If deletion is risky, mark it "observe next run" rather than deleting immediately. If every candidate is deferred, state explicitly why no actual deletion was made this run.

## Capability Boundary

Easier to verify: format compliance, missing fields, explicit contradictions, unresolved definitions, simple strategy comparison, test-case coverage, repeated output failures.

Harder to verify: fun, taste, feel, beauty, rhythm, persuasion, brand fit, human satisfaction.

For hard-to-verify qualities, do not pretend certainty. Add human review points, prototype tests, sample comparisons, or observation criteria instead.

## Anti-Patterns

- Treating every artifact failure as a workflow failure, then adding constraints
- Rewriting the whole workflow every run
- Expanding checklists without deleting anything
- Making unverifiable qualities look verified
- Hiding uncertainty
- Turning a compact workflow into a bureaucracy

## Output

Load `references/improvement-log-template.md` at output time.

Keep changes small, reversible, and testable in the next run.

## Companion Skills

- `empirical-prompt-tuning` — empirical accuracy measurement of skills using subagent dispatch; use when you want to measure success rate across scenarios
- `extracting-agent-skills` — extracting reusable skills from completed or abandoned projects


## Skill: `running-headless-godot`
*Source: agentic-gamedev-skills-main*

Rules for making headless Godot (4.2+) development reproducible, avoiding drift and environment-specific failures.

Scope:
- Godot 4.2+ (Godot 3.x is out of scope)

Required rules (highest priority):
- Always use `--headless --path <PROJECT_DIR>` (removes `cwd` dependency)
- Always capture logs under the project. Use `2>&1 | tee <PROJECT_DIR>/logs/<name>.log` for commands
  that terminate themselves, and capture Godot's status from `${PIPESTATUS[0]}`. When `timeout` is
  the only termination mechanism, redirect directly with `> <PROJECT_DIR>/logs/<name>.log 2>&1`
  and capture `timeout`'s status explicitly; do not pipe that run through `tee`.
- Always set project-local `XDG_DATA_HOME`, `XDG_CONFIG_HOME`, **and** `XDG_CACHE_HOME` for any scripted Godot run. Set all three together — Godot writes to all three categories, and partial redirection still hits the unwritable default for the unset ones. Required to avoid CI/sandbox write failures (`Can't open file for writing: ~/.config/godot/...`); harmless on a developer machine because the only effect is that per-project metadata/cache live under `<PROJECT_DIR>/.godot-xdg/` instead of the user's globals. Add `.godot-xdg/` to `.gitignore`.
  - These `export`s affect every process started from the same shell, not just `godot`. If the same shell session also runs non-Godot tooling that honors XDG vars (e.g. a Node/Playwright browser-automation step for web-export testing), that tooling's own cache/data lookup silently moves under `<PROJECT_DIR>/.godot-xdg/` too and can fail to find things it installed elsewhere (observed: Playwright reporting a missing browser executable). Export these three vars only in the specific command/subshell that invokes `godot`, or explicitly unset/restore them before running unrelated tools in the same shell.
- Never edit `.tscn` as raw text (edits must go through `--headless --script`)
- For repeated validation commands, standardize them as `tools/*.sh`; after manual tweaks, re-run via the same scripts
- If `res://tools/godot_apply_patch.gd` is missing, copy `tools/godot_apply_patch.gd`, resolved relative to this loaded `SKILL.md`, to `<PROJECT_DIR>/tools/godot_apply_patch.gd` before running patch commands
- Keep startup smoke and logic tests separate: smoke starts `run/main_scene`; `run_tests.gd` holds project-specific logic checks

## Minimum smoke wrapper template

For repeated startup verification, standardize as `<PROJECT_DIR>/tools/smoke.sh`. Other repeated invocations (`run_tests.sh`, `export_web.sh`, ...) follow the same shape — only the godot arguments and the log filename change.

```bash
#!/usr/bin/env bash
set -euo pipefail
PROJECT_DIR="$(cd "$(dirname "$0")/.." && pwd)"

# Project-local XDG (always; see Required rules above).
export XDG_DATA_HOME="$PROJECT_DIR/.godot-xdg/data"
export XDG_CONFIG_HOME="$PROJECT_DIR/.godot-xdg/config"
export XDG_CACHE_HOME="$PROJECT_DIR/.godot-xdg/cache"
mkdir -p "$XDG_DATA_HOME" "$XDG_CONFIG_HOME" "$XDG_CACHE_HOME" "$PROJECT_DIR/logs"

# Smoke = launch run/main_scene headlessly, quit after a few frames.
# --quit-after <N> bounds the run by frame count.
godot --headless --path "$PROJECT_DIR" --quit-after 60 \
  2>&1 | tee "$PROJECT_DIR/logs/smoke.log"
echo "godot_exit=${PIPESTATUS[0]}"
```

Pass criteria for smoke:
- Captured exit code (`${PIPESTATUS[0]}`) is `0`.
- `logs/smoke.log` contains no `ERROR`, `SCRIPT ERROR`, `Failed to load`, or `Parse Error` line outside the project's known-warning whitelist (see `references/headless_cli.md`).
- A startup-visible marker is present (e.g. a `print()` from the main scene's `_ready`, or absence of "Main scene can't be loaded").

If you get stuck, provide:
- Full command lines and `logs/*.log`
- `godot --version` output
- Whether `export_presets.cfg` exists (when exporting)

Out of scope:
- GUI/OS-specific setup beyond the project-local XDG wrapper
- Level design, render validation, performance tuning
- Game-specific scoring, win/loss rules, controls, and simulation policies

When you need details, read these files (relative to this skill's base directory):
- `references/headless_cli.md` — CLI conventions, XDG setup, known warnings
- `references/export_and_import.md` — export/import rules
- `references/scene_editing_via_godot.md` — safe `.tscn` editing, patch JSON schema and operations
- `references/testing_headless.md` — headless testing strategy

If unsure about Godot CLI or features, consult:
- https://docs.godotengine.org/en/4.4/tutorials/editor/command_line_tutorial.html
- https://docs.godotengine.org/en/4.4/tutorials/export/exporting_for_dedicated_servers.html
- https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html


## Skill: `scaffolding-godot-mini-games`
*Source: agentic-gamedev-skills-main*

The bundled `assets/godot-base/` is infrastructure, not gameplay or visual/audio
identity. After copying it, keep `main.gd` as orchestration and implement
game-specific responsibilities in focused scripts.

Set `SKILL_DIR` to the absolute directory containing the loaded `SKILL.md`
(including plugin installs). Inspect a nonempty destination first; never overwrite
unrelated work without explicit fresh-scaffold authorization. Then run:

```bash
PROJECT_DIR=tmp/games/<slug>
mkdir -p "$PROJECT_DIR"
cp -R "${SKILL_DIR:?Set SKILL_DIR to this skill directory}/assets/godot-base/." "$PROJECT_DIR"/
mkdir -p "$PROJECT_DIR/logs" "$PROJECT_DIR/build/web"
```

Use project-local XDG directories for this and every later headless Godot command:

```bash
export XDG_DATA_HOME="$PROJECT_DIR/.godot-xdg/data"
export XDG_CONFIG_HOME="$PROJECT_DIR/.godot-xdg/config"
export XDG_CACHE_HOME="$PROJECT_DIR/.godot-xdg/cache"
mkdir -p "$XDG_DATA_HOME" "$XDG_CONFIG_HOME" "$XDG_CACHE_HOME"

if godot --headless --path "$PROJECT_DIR" --version > "$PROJECT_DIR/logs/version.log" 2>&1; then
  version_status=0
else
  version_status=$?
fi

if timeout 5s godot --headless --path "$PROJECT_DIR" > "$PROJECT_DIR/logs/smoke_main_initial.log" 2>&1; then
  smoke_status=0
else
  smoke_status=$?
fi

printf 'version_exit=%s\nsmoke_exit=%s\n' "$version_status" "$smoke_status"
```

Pass only when `version_status=0`, the log reports Godot 4.2+ with no missing
project or parse error, and `smoke_status=124` (the template has no quit hook).
Any non-whitelisted `SCRIPT ERROR` or `ERROR:` in the startup log fails the check.

Validation milestones:
- Post-copy: version check plus startup smoke is enough; the template intentionally has no game-specific logic.
- Post-implementation: add or update project-specific `res://tools/tests/run_tests.gd` before claiming logic, telemetry, scoring, or balance coverage.
- Pre-export: run startup smoke again, run project-specific tests when present, then export Web to `build/web/index.html`.

Preserve Web canvas sizing unless `project.godot`, `export_presets.cfg`, and
`web/custom_shell.html` change together. Never put machine-specific export-template
paths in the bundled template; a copied project may use absolute local custom
template paths with project-local XDG directories.

Before editing the template read `assets/godot-base/TEMPLATE_SCOPE.md`. For later
Godot work, read `references/visual-implementation-patterns.md` when implementing
`directing-game-visuals`, and `references/godot-balance-pattern-examples.md` when
implementing `evaluating-gameplay-balance` patterns.


## Skill: `smoke-testing-web-games`
*Source: agentic-gamedev-skills-main*

# Smoke-Testing Web Games

Run this real-browser gate once per completed change unit that can reach the game runtime. It catches environment and input-handler failures that mocks or idle-only tests can miss.

## Requirements and Usage

- Node 18+ and Playwright with Chromium installed in the project under test. The script resolves `playwright` from the directory where it runs.
- Network access when the page loads CDN resources; failed loads surface as console errors.
- Run from the game project directory:

```bash
node <skill-dir>/scripts/smoke-test.mjs path/to/index.html            # 3s idle, 6s input
node <skill-dir>/scripts/smoke-test.mjs http://localhost:5173 --idle 5 --input 10
```

Serve over HTTP when the game uses ES modules, `fetch`, or other origin-restricted features.

The harness runs these phases in order:

1. **load** — navigate through the `load` event; navigation failure is immediate failure.
2. **idle** — wait untouched for startup and frame-loop errors.
3. **input** — send scattered pointer taps, Space and arrow-key taps, plus a short arrow-key hold, with pauses for timers and spawns.

It prints each error with its phase. Exit `0` means PASS, `1` means a runtime error or load failure, and `2` means a harness problem such as missing Playwright or bad arguments.

## Boundaries

- A PASS means only that the page loaded and survived the exercised idle/input paths without reported errors. It does not prove that the loop started or that mechanics, audio, visuals, performance, difficulty, or balance are correct.
- For state transitions or scoring formulas, use `probing-web-game-mechanics`; test silent no-op behavior with a dedicated runtime check.
- The generic input schedule does not cover custom keys. Extend it or report those controls as untested.
- Treat CDN/network errors as failures, but rerun before attributing a flaky external load to game code.

## Harness Self-Test

```bash
node scripts/smoke-test.mjs assets/fixtures/fixture-ok.html                    # PASS, exit 0
node scripts/smoke-test.mjs assets/fixtures/fixture-input-crash.html           # FAIL, exit 1
node scripts/smoke-test.mjs assets/fixtures/fixture-input-crash.html --input 0 # PASS: idle misses the bug
```


## Skill: `stress-testing-game-concepts`
*Source: agentic-gamedev-skills-main*

# Stress-Testing Game Concepts

Try to falsify the design claims that can be tested from the available rules or behavior. Do not answer the vague question "is it fun?". Determine whether the claimed decisions, tradeoffs, and skill expression survive adversarial analysis.

## Scope

This skill works independently on:

- a natural-language concept;
- a rules/spec document;
- a transition model or simulator;
- an early playable prototype plus observations or telemetry.

Missing executable evidence is `unknown`, not failure.

Accept stable concept records from another workflow when available, but do not require them. Preserve supplied IDs and mechanism signatures; otherwise assign stable IDs before analysis. Show equal-format normalized causal/mechanism fields before or beside pitch prose when comparing concepts.

## Workflow

1. **Extract the causal model.** Identify actions, state read by the player, automatic dynamics, progress/scoring, failure/loss, and claimed skill expression. Attach source/method provenance to imported evidence and derived verdicts. Do not fill material gaps with favorable assumptions.
2. **List falsifiable claims.** Examples: "timing matters", "taking danger enables more score", "safe play sacrifices future options", "experts can recover from states novices cannot".
3. **Run the failure taxonomy.** Read [references/failure-taxonomy.md](references/failure-taxonomy.md).
4. **Attack with simple policies.** Read [references/policy-library.md](references/policy-library.md). Use only policies applicable to the control scheme and state model.
5. **Probe the key decision.** Construct at least two reachable states where different actions should be preferred for different reasons. If this cannot be shown, record an agency-collapse risk.
6. **Trace consequences.** For discrete enough rules, trace 3–8 decision steps. If a faithful simulator or prototype exists, prefer executable tests over verbal confidence.
7. **Separate evidence states.** Classify each major claim as `fails`, `weak`, `unknown`, or `survives`. A whole concept is `hard_reject` only when a demonstrated core defect makes its stated loop nonfunctional or strategically empty.
8. **Specify the next discriminator.** For every unresolved important claim, state the smallest test that could materially change the conclusion.
9. **Record review after named tests.** When a named prototype or playtest produced human observations, use [references/human-review.md](references/human-review.md). Interactive work may request review before the next investment; unattended or batch work must finish as `review_pending` rather than block or invent evidence.

## Hard-rejection policy

Hard reject only from demonstrated core defects, such as:

- required progress/success is unreachable;
- unavoidable failure occurs regardless of meaningful action;
- a simple state-blind policy dominates every described alternative in the relevant state range;
- nominal actions collapse to strategic equivalence and no recurring choice remains;
- a required rule is contradictory or underspecified enough that the core loop cannot be defined;
- the claimed core interaction cannot exist within a stated hard constraint.

Do not hard reject because a concept is unfamiliar, visually plain, hard to pitch, risky, or dependent on tuning.

A stress-test classification is diagnostic evidence with provenance. Downstream curation may retain it, but must not automatically map `fails`, `weak`, `unknown`, or `survives` to `hard_reject` or an ordinal evidence score. A downstream `hard_reject` needs its own demonstrated reason, accepted evidence type, and provenance.

## Repair boundary

Default behavior is diagnosis, not redesign. If the user asks for repairs, first preserve the failure trace, then suggest the smallest rule-level change that targets that trace. Do not bury the diagnosis under a rewritten concept.

## Output contract

Use [references/report-contract.md](references/report-contract.md). Evidence must name the tested policy, trace, invariant, telemetry observation, or missing information. Never use an LLM's holistic fun judgment as evidence.

## Routing and handoff

Use this skill to attack existing concepts without redesigning them by default. Use `exploring-game-design-space` when the primary need is to generate structurally varied hypotheses, and `curating-game-concept-portfolio` when the primary need is coverage-based selection from a supplied set. All three can run independently; preserve stable IDs, normalized signatures, provenance, and unknowns when handing records between them.

## Completion criteria

- every hard rejection has a reproducible reasoning trace or executable observation;
- unknown is distinct from negative evidence;
- simple-policy viability is not confused with dominance;
- positive claims describe observable strategic behavior;
- the report identifies the cheapest next test for consequential unknowns.
- preference and approval are never reported as evidence, and observed human evidence names its test context and observation.


## Skill: `styling-web-game-typography`
*Source: agentic-gamedev-skills-main*

Use this skill when a game needs intentional text styling, font adoption, or license-compliant font bundling for distribution.

Default artifacts:
- `<PROJECT_DIR>/TYPOGRAPHY_DECISION.md` — typography decisions, role mapping, fallback/adoption state, license status.
- `<PROJECT_DIR>/VISUAL_DESIGN.md` — short visual-policy summary (roles, size hierarchy, colors, event text effects); do not duplicate font provenance or license detail here.
- `<PROJECT_DIR>/assets/fonts/` — bundle ONLY adopted font weights, not bulk candidate dumps.
- `<PROJECT_DIR>/licenses/fonts/` — full license texts for adopted fonts.
- `<PROJECT_DIR>/THIRD_PARTY_LICENSES.md` — adopted external font source and license summary.

When updating an existing project, inspect its current theme/style directory, typography docs, font directory, and license directory before choosing file paths. If the named project path is absent, produce a standard path-based plan and state that project inventory was skipped.

During fallback-font implementation, explicitly record that no external font is adopted yet and do not create font license files or third-party font entries.

During font adoption, bundle only the selected weights. If fonts came from a scratch/download folder, verify the exact source release and license before copying; if provenance cannot be established, re-acquire only the selected weights from an authoritative source.

Core rules:
- Centralize font, color, and size through the engine's theme/style system; minimize per-element overrides.
- Use explicit roles: Heading, Info, Numeric, and Emphasis.
- Keep HUD text informational; reserve emphasis treatments for events.
- Use stable-width (monospaced or tabular) numeric presentation for score, timers, and counters.
- Ensure text stays readable over motion or noisy backgrounds with outline, shadow, or contrast bands.
- Bundle only adopted fonts and include their license texts.
- For procedurally rendered effect text (engine canvas / `_draw` / immediate-mode draw API), handle baseline positioning, horizontal centering, and outline/shadow composite offsets explicitly; verify the rendered result in the actual export target.

Workflow:
1. Start with the engine's default/fallback font during early implementation.
2. Define role tokens in a theme/style resource.
3. During final adoption, compare candidate fonts against visual direction and readability.
4. Select the minimum weights needed for the roles, then bundle only those files.
5. Update license docs and export-target checks (e.g. ensure non-resource license text files are not dropped on web export).

References:
- `references/typography-implementation-guide.md` — engine-agnostic guide: design principles, phased flow, theme tokens, implementation patterns, license operation, deliverables, review checklist, web visual check, anti-patterns.
- `references/godot-patterns.md` — Godot 4.2+ specifics: `Theme` / `ThemeDB.fallback_font` / `FontFile` setup, `Label` vs `_draw()` choice, `draw_string()` baseline + composite offset (with GDScript pattern), `res://` paths, Godot Web export font-drop check.


## Skill: `verifying-turn-based-games`
*Source: agentic-gamedev-skills-main*

# Turn-Based Game Verification

A reusable contract + measurement methodology for two-player turn-based games.

Two parts:

1. **Engine Interface Contract** — pure-function shape any conforming engine must satisfy, enabling search, replay, and quality analysis to be written generically.
2. **Quality Measurement Methodology** — vocabulary and metrics for judging game quality beyond raw win-rates.

This skill prescribes the *what* (contract and metric definitions). It does not prescribe language / runtime / file layout / build system / tooling commands, ideation or tag workflows, player-facing documentation format, or engine code generation — those are project-local choices.

---

## Scope

In scope:

- Two-player, strict alternating turns
- Perfect or imperfect information
- Finite turn cap
- Deterministic RNG via explicit seed (no side-effect randomness)

Out of scope (do not apply):

- Simultaneous actions, reaction/interrupt windows
- 3+ players
- Real-time / non-turn-based
- Single-player puzzles

If the target game does not fit the in-scope list, stop and tell the user this skill does not apply rather than forcing the contract.

---

## Part 1: Engine Interface Contract

The engine MUST expose these pure functions. Signatures shown in TypeScript-ish notation; translate to the host language as needed.

```
init(config?: Config, seed?: number): State
step(state: State, action: Action): { state: State, reward?: number, done: boolean, info: object }
getLegalActions(state: State): Action[]
getObservation(state: State, playerId: PlayerId): State
getResult(state: State): { done: boolean, winners: PlayerId[], reason: string, scores?: Record<PlayerId, number> }
scoreState(state: State, playerId: PlayerId): number
replayLog(state: State): string
cloneState?(state: State): State
```

Contract notes:

- `getLegalActions` and `step` use `state.currentPlayer` implicitly. The contract assumes strict alternating turns; do not extend it to simultaneous play.
- `state.history: Event[]` MUST exist and MUST be appended to inside `step`. `replayLog` is a pure formatter over `state.history`; no external collector.
- `state.rngSeed` MUST exist; all randomness inside `step` derives from it deterministically. No `Math.random()`, clock reads, or other side-effect randomness.
- `getObservation` returns the same `State` type with hidden fields nulled or masked, NOT a different observation type. This keeps bots type-compatible with the engine.
- `getResult` replaces a simpler `getWinner` so callers can distinguish *win-by-HP* / *win-by-deck-out* / *draw-by-turn-cap*. The `reason` string is required.
- `scoreState` is required by the measurement layer (Part 2). An engine that omits `scoreState` cannot be quality-evaluated by this skill.
- `cloneState` is only required when `State` is not fully immutable. If the host language guarantees immutability (or you use structural sharing), omit it.

### Required invariants

- No global mutable state.
- `step` does not mutate its input state. Branch search via `step(cloneState(s), a)` or rely on immutability.
- **Replay determinism**: given a fixed `seed` and a fixed action sequence, `init` followed by repeated `step` produces byte-identical states across runs.
- **Single illegal-action policy**: choose ONE and document it in the engine — throw, return `{ state: s, done: false, info: { illegal: true } }` without state change, or auto-pass. Do not mix policies.
- `Action` and `State` must be JSON-serializable (replay, persistence, search caching all depend on this).

### Pre-implementation checklist

Before writing the engine, the rules document must specify:

- Exact data model for `State` (turn, currentPlayer, public board, private state, rngSeed, history)
- All terminal conditions in priority order, each with its `reason` string
- Action schema and preconditions for each action type
- Pass behavior when `getLegalActions` returns empty
- Hidden information policy (which fields are nulled in `getObservation`)
- Numeric caps that guarantee finite game length

If any item above is unspecified, do not start engine implementation — return to rule design first.

---

## Part 2: Quality Measurement Methodology

Once the engine satisfies Part 1, evaluate quality on two layers.

Run Part 2 when quality itself is the question: a new or reworked rule set, an explicit balance or bot-strength assessment, or a change to `scoreState`, action legality, or bot logic. UI, wording, rendering, and pure serialization changes that leave the rule semantics untouched need the Part 1 contract checks only — do not re-run the ladder and metric suite for them.

### Layer A: Win-rate ladder

Implement three bots over the contract:

- **Random** — uniform sample from `getLegalActions`
- **Baseline** — greedy 1-step argmax of `scoreState`
- **Strong** — shallow search (1–2 ply lookahead) over `scoreState`

Measure with **N ≥ 200 games per matchup**, swapping seats to control for first-move advantage.

| Metric | Definition | Target |
|---|---|---|
| Baseline vs Random win rate | Fraction of games the Baseline bot wins against Random, averaged across swapped seats | ≥ 0.65 |
| Strong vs Baseline win rate | Fraction of games the Strong bot wins against Baseline, averaged across swapped seats | ≥ 0.60 |
| First-player advantage | win-rate gap between seats in the same matchup | ≤ 0.10 |
| Action usage distribution | per-action usage rate, per bot | no core action below 0.05 |

### Layer B: Experience metrics

Per game, snapshot `scoreState` each turn. Derive WP (win probability) as `WP = sigmoid((score0 − score1) / T)`. Calibrate temperature `T` per game so that Random-vs-Strong terminal WP for Strong averages ≈ 0.9.

| Metric | Definition | Target |
|---|---|---|
| Tension Score | std-dev of the WP time-series | 0.15–0.35 |
| Lead Change Count | times WP crossed 0.5 | ≥ 2 per game |
| Comeback Rate | fraction of games won by a player who had WP ≤ 0.25 | 0.05–0.25 |
| Flatness Ratio | fraction of games with ≥ 5 consecutive turns of \|ΔWP\| ≤ 0.03 | ≤ 0.20 |
| Final-Stretch Volatility | WP std-dev in the last 25% of turns | ≥ 0.8 × Tension Score |
| Decision Density | mean count of distinct legal actions per turn | game-dependent; report distribution |

### Failure-pattern checklist

When metrics miss targets, look for:

- **Degenerate strong play** — Strong wins but uses only 1–2 distinct actions
- **Dead mechanic** — a specific action never used by any bot (dominated or over-costed)
- **Seat-order flip** — win/loss reverses entirely when seats swap (first-move balance broken)
- **Low-impact loop** — long games dominated by repeated near-zero ΔWP turns

### Improvement-loop discipline

- Change either rules OR bots in a single experiment, never both. Attribution dies if both move.
- Define pass/fail thresholds **before** the rerun, not after the numbers come back.
- Keep a per-experiment changelog: hypothesis / changed files / before-after metrics / decision (adopt or revert).
