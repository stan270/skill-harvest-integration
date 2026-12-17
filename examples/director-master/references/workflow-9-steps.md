# General directing workflow in 9 detailed steps

Each step specifies outputs, gates (pass before proceeding) and sources. Integrated from cinematic-director (13 steps), film-director (4 steps), video-director (8 stages), video-shotcraft (stages 0–7), seedance-2.5-director (9 steps plus final audit), shot-director (6 steps), visual-skills (drama-first routing) and xhs-visual-director (10 steps, illustrated variant).

Use the steps appropriate to this round's delivery stage. See [task routing](routing.md) for steps requiring imaging, rendering, playback or editing tools. If capabilities are missing, first deliver the verifiable text plan and identify media outputs awaiting production or verification.

## 1. Intake

- Produce a one-page brief covering the dramatic core in one sentence, purpose/audience/platform, duration, aspect ratio, frame rate feel, sound policy and delivery format. Mark inferences “Default.”
- Allow at most one round of questions (≤6 questions, each with options and a recommendation). Proceed after user approval of the brief or a recorded DECISION in autonomous mode.
- Clarify ambiguous project goals. Identify missing assets accurately and use descriptions as placeholders if needed. Finalize numbers or interface demos only with sources. Record baseline version, acceptance scope, actual delivery entry point and authorization limits. For ambiguous upload, publication or overwrite targets, first confirm account, service, directory and authorization. Proceed independently with routine reversible checks.

## 2. Breakdown & Beats

- Produce a beat sheet (event, emotional turn and estimated duration per beat), emotional arc, climax and “unfinished business.”
- Require each beat to introduce information or shift emotion. For shorts needing a fast opening, put visible action, conflict or key information in the first second.
- Set three clocks — story time, screen time and rhythm (with music, lock the beat grid at one beat = 60/BPM seconds).

## 3. Style & Lock

- Produce a style plan, [asset lock table](shot-card-and-lock-table.md) and continuity checklist.
- Require a locked source for each asset appearing on screen. For planning alone, describe specific requirements for missing assets in text. Supply all necessary references before media production.
- Ground consistency in references beyond words alone (film-director core idea 3). Lock appearance while allowing performance and state to change.

## 4. Shot List

- Build the shot list from [shot cards](shot-card-and-lock-table.md). Specify transitions to and from each shot according to genre, including hard cuts, occlusion, match cuts, white flashes, continuation, push-through, medium changes or doorway passage.
- Apply three mandatory audits. ① Intervals are continuous and seamless and sum to total duration. ② Dialogue fits at about 2.5–2.8 words/second (count Chinese characters separately) with time for reactions. ③ Each shot has one primary camera move (at most two moves with a trigger point). Specify start and end frames and speed in full.
- Establish spatial relationships before staging action. Give scale references in wide shots. Design the first frame for the delivery context. For intentional black frames, explain their narrative or transition purpose.

## 5. Proof before video (gate)

- Produce character look images (one set per character/state), keyframes (shots requiring a fixed opening) and style frames (code-rendered video).
- Before generation confirm each keyframe meets project requirements. When new characters need to stand apart from existing ones, compare silhouettes side by side if useful. With text output alone, deliver sample frame descriptions and acceptance criteria.
- Decide everything possible before generation to reduce rerolls. Explicitly leave room for desired surprises and shoot a small sample first. Before expensive modeling/generation, preview high-risk motion with a white model or low-cost rehearsal. Check start, midpoint, end, direction, scale reference, camera position and exit point. Stills establish only static conditions.

## 6. Prompt adaptation

- Produce one prompt draft per unit, first in the internal structure and then in model syntax.
- For a specified tool, check syntax and asset reference rules against available official documentation. Pass user-finalized wording through unchanged.
- Organize prompts by global intent, asset bindings, chronology, sound, continuity and constraints. For continuation, identify whether to prepend or append and record the corresponding first or last frame. Include complete continuity requirements in each segment.

## 7. Generate & Check

- Produce finished segments and a frame-sampling review record for each (what was followed and where it diverged).
- Check each segment immediately after generation. Address failures on the spot (reshoot/change one thing and reshoot/defer to post). Never accumulate problems until the end.
- Choose among multiple versions of key shots. Inspect extracted frames at native size. Prioritize correctness before polish and adjust the budget as you shoot to favor climax shots. For A/B comparisons, hold conditions constant (preceding context, duration, sound, etc.) and vary one key factor.
- For partial approval, log approved shots/timecodes, sample version, verified and unverified dimensions, locked items and next segment scope. Default to a 3–6 second sample with sound (adjust for shot length and follow sound policy for silent projects), including the previous shot's ending and the next shot's action result. Watch motion muted, listen to the join with sound on, and play continuously to verify camera and movement for a continuous take. Approval covers only the verified scope and dimensions. Recheck the next segment and new joins. Never expand in bulk based on first-segment approval or present static inspection as motion or listening checks. Before final assembly, verify archival footage against original timecodes, complete action, native aspect ratio/resolution, markings and provenance.

## 8. Sound & Edit

- Produce a sound plan (clock source, BGM policy, dialogue/narration, ambience and SFX sources) and edited film.
- Cut according to the shot list's “Transition” column. Check brightness, composition and action continuity at every join. Follow project sound agreements, e.g. retain ambience first and add background music across the film later.
- Handle rhythm, speed changes, aspect ratio, grading and local repairs together here. Avoid repeated regeneration.
- For finished films with sound, follow the [segment loudness checks](qc-checklist.md#segment-loudness-checks) on the final mix export. Measure the whole film and key segments (narration, quietest action, climax/loudest passage, transitions). Record actual listening and metrics. After remixing or re-exporting, retest affected segments and the whole film. Never substitute the whole-film average for local measurements.

## 9. QC Loop and repairs

- Produce a report using the [final checklist](qc-checklist.md). Attach repair cards when fixes are needed.
- Block final acceptance for required items needing repair or unverified. Clearly labeled samples awaiting verification or text handoffs are allowed. Never present them as accepted finished films. Change one variable per fix, leave images outside scope untouched, recheck and compare consistency outside scope.
- Record passed, needs repair, unverified and not applicable items separately. If playback or listening is unavailable, mark corresponding items such as audio, lip sync and motion continuity unverified. Build a delivery manifest per the [version and actual delivery checks](qc-checklist.md#version-and-actual-delivery-checks). Verify rerun entry point, actual tracks/assets, finished film and credits at current timecodes. After checking authorization, read back from the actual delivery link or path and verify playback as the recipient would use it. After remixing, editing, re-encoding or changing the delivery entry point, invalidate affected evidence and recheck. Resending the link alone is insufficient.
