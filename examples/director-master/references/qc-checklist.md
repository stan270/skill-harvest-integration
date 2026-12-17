# Final checklist and repair cards

## Final checklist (check each item in step 9 and cite conclusions in the delivery report)

Verify each item with available materials and tools. For planning-only delivery, check timing, text and continuity requirements and mark finished-film checks not applicable. When a finished film is required but cannot yet be viewed or measured, mark corresponding items unverified. Record subject/version, timecode or scope, method, evidence and conclusion (passed/needs repair/unverified/not applicable) for each. Explain why inapplicable items fall outside this round's scope. Never use that status for missing evidence. Required items needing repair or unverified block final acceptance. Clearly labeled samples awaiting verification or text plans may be delivered.

**Partial acceptance boundaries**
- [ ] Record the locally approved version, shots/timecodes, verified dimensions, locked items, unverified dimensions and scope of the next segment. Partial approval does not cover the entire film.
- [ ] Preview high-risk motion at low cost first. Check new segments with a minimal sample including the previous shot's ending and action result. Accept new joins and later shots separately without carrying over the first segment's conclusions.
- [ ] After repairs or extensions recheck affected scope and adjacent joins. Map even unaffected evidence to the current version.

**Structure and duration**
- [ ] Intervals are continuous without overlaps or gaps. Sum = total duration.
- [ ] Dialogue/narration fits inside each segment with time to listen and react.
- [ ] Frame 0 is deliberately designed (short videos feature motion/conflict or a flash-forward hook).

**Continuity**
- [ ] Character identities, headcount, wardrobe and prop ownership stay consistent throughout.
- [ ] Geography, axis, screen direction and eyelines agree. Establish geography before action.
- [ ] Light direction, palette and subject scale have no abrupt jumps.
- [ ] Check every join against the shot list's transition. No jarring hard cuts except by design.

**Shots and action**
- [ ] Each shot has one primary camera move with start, end and speed as specified on the card.
- [ ] Action follows cause and effect. Reactions follow triggers (hear before turning, take a hit before falling).
- [ ] No limb distortion, disappearing props, props switching sides or elements leaving their scene container.
- [ ] Direction, scale, fixed/moving camera, reference objects and exit point match shot intent. Cut only once the action produces a readable result.
- [ ] For archival material, verify original timecodes, complete action, native resolution/aspect ratio, markings and provenance. Never present delivery resolution as source clarity.

**Sound**
- [ ] Apply sound policy with BGM/dialogue/ambience consistent with locked decisions.
- [ ] Check technical loudness per delivery requirements (e.g. LUFS, peaks). Confirm audio content and perceived sound through actual playback.
- [ ] Finished films with sound pass [segment loudness checks](#segment-loudness-checks), with measurement and listening evidence for both quietest action and climax. Whole-film LUFS compliance alone cannot establish segment passes.

**Technical delivery**
- [ ] Resolution, frame rate and encoding match project agreements.
- [ ] For progressive web playback, check container support for fast start. For example, MP4 needs moov at the beginning of the file.
- [ ] Inspect extracted frames at native size. Avoid reduced contact sheets for verification.
- [ ] Complete [version and actual delivery checks](#version-and-actual-delivery-checks). Project, finished film, audio tracks and cover/credits (if applicable) share the same approved version. The actual delivery entry point works.

## Segment loudness checks

Apply to finished films with sound required this round. Explicitly silent projects are exempt. For planning alone, list segments to measure and criteria without reporting measured values.

1. Measure the final mix export. Never substitute individual tracks or early samples. Use the final timeline to select the whole film, representative narration, quietest key action, climax/loudest passage and necessary transitions. Cover known weak passages. Record start and end timecodes, purpose and expected dynamics.
2. Using the same measurement method, audio track and conventions, record segment integrated LUFS (I), true peak (dBTP, mark unverified if unsupported), whole-film metrics and differences between key segments (LU). If a segment is too short or below threshold for a valid integrated reading, mark it unavailable. Use suitable momentary/short-term metrics or listening instead. Never calculate differences across incompatible measures.
3. Prioritize user/platform criteria. Without them, record project targets, expected dynamics and conditions for reviewing anomalies. Never impose one LUFS or intersegment difference threshold on all projects. Investigate large differences without automatically flattening dynamics. Narration must be intelligible, key actions distinguishable and the climax impactful, with no unintended clipping. Listen on ordinary speakers at a typical recipient volume. Numbers cannot replace listening.
4. After remixing, editing or encoding, remeasure the whole film, affected segments and joins on the new export. Record old and new values and listening conclusions. Mark unavailable measurements and listening separately as unverified. Never enter guesses.

FFmpeg `ebur128=peak=true` can measure loudness. These commands are templates only. Substitute actual timing values and paths. `DURATION` is elapsed seconds, distinct from the end timecode. Explicitly select the delivery audio track when necessary.

```sh
ffmpeg -hide_banner -nostats -i "final.mp4" -map 0:a:0 -af ebur128=peak=true -f null -
ffmpeg -hide_banner -nostats -ss START -t DURATION -i "final.mp4" -map 0:a:0 -af ebur128=peak=true -f null -
```

Record `version | start/end timecodes | track | purpose/target | I (LUFS) | true peak (dBTP) | difference (LU, identify reference segment) | method/log | listening evidence | conclusion`.

## Version and actual delivery checks

- Build a delivery manifest with approved version ID, project entry point and rerun command/configuration, actual asset and audio versions (paths and available SHA-256 or equivalent content identifiers), export parameters, finished filename/byte count/content identifier, cover and credits sheet versions (if applicable), and delivery link or path. Record each export specification separately. Bind credit/source timecodes to each final timeline.
- Check actual project references beyond filenames. Rerun or inspect reproducible inputs and configuration. Mark old mix, asset or timecode references as needing repair. When reruns cannot be verified, mark unverified and make no reproducibility claim. For finished-film-only delivery without agreed project delivery, project delivery may be inapplicable. Always check any promised project/film consistency.
- Before external delivery verify destination service, account/permissions, directory, file and authorization to overwrite/publish. Never guess or bypass permissions. After upload read back the filename, byte count and available content identifiers from the recipient's actual link or path and compare with the local manifest. Equal byte counts alone cannot prove identical content.
- Open the actual entry point as it will be used. Verify permissions, startup, seeking or downloading (per delivery requirements), playback and listening. Local playback, an upload receipt, HTTP success or link existence alone cannot establish recipient access. Where recipient permissions or equipment cannot be represented, explicitly mark unverified and specify the identity and environment checked.
- If access fails, first distinguish file corruption/version, link destination/permissions and player/encoding/progressive playback issues. After repair retest through the same actual entry point. Avoid blind resends. Any project, mix, export or entry point change invalidates related old evidence. Update the manifest and recheck affected items. With outstanding mandatory checks, withhold final delivery approval.

## Repair card (one per issue)

```
Scope: <timecode or shot number>
Baseline version and verified dimensions: <project/finished film version and evidence>
Keep unchanged: <elements outside scope that must remain consistent>
Current state: <what the issue looks like on screen>
Target: <observable state after repair>
Forbidden shortcuts: <false fixes such as zooming and cropping to conceal flaws, changing style without reason or changing user-locked content>
Recheck: <affected scope, adjacent joins, version and evidence updates, unverified items>
```

Change one variable at a time. Fix structure and action before surface details. After each change, check consistency outside scope before verifying the target itself. If two repair rounds fail on the same issue, stop and present options to the user. Never reroll indefinitely.
