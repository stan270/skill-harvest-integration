# Style profile registry (preserve distinctions)

The general 9 steps provide the shared workflow. Profiles apply it in different ways. At intake choose **1 primary profile** per project and optionally borrow **≤2 modules** (see combination rules below). Each profile specifies triggers, which of the 9 steps it changes, unique mechanisms and costs.

## P0 General (default)
- Trigger when the user names no profile, the task is unclear or several profiles overlap.
- Follow all 9 steps unchanged and use conventional settings for the genre.
- No unique mechanism. Its strength is reliability.

## P1 Auteur (source cinematic-director)
- Trigger when the user names a director or film style or a short film series needs consistent visual storytelling.
- Add subtext analysis to step 2. In step 3 choose one style reference and record actionable shot size, lighting, motion and editing parameters. See the [source table](routing.md) for available upstream style parameters or delivery modes.
- Carry one set of style parameters through storyboards, keyframes and editing.
- This requires the most planning (13 steps). Avoid the full process for a rushed single segment.

## P2 Drama first (source visual-skills)
- Trigger for plot- or emotion-driven films such as short dramas, motion comics and narrative shorts, or complaints like “Beautiful images but no drama” or “The prompt is full of adjectives and nothing works.”
- In step 2 check for desire, obstacle, space, eyelines and rhythm. Judge cut points by Walter Murch's six editing criteria. In step 6 write prompts in the language required by the user or target tool. Check environmental pressure, physical micro-movements and one filmable detail per shot.
- Enforce the strictest adjective blacklist. Output formats A–F (single prompt/multiple segments/storyboard table/prompt audit/director's statement/JSON).
- This is excessive for pure visual spectacle without a plot.

P2's scene formula and three-detail check are translated and adapted from Serge Shima's [visual-skills](https://github.com/smixs/visual-skills/tree/61a60d317f). The relevant adaptations are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [original attribution notice](https://github.com/smixs/visual-skills/blob/61a60d317f/NOTICE).

## P3 Live-action production (source film-director)
- Trigger for multi-shot narrative shorts with **high spatial continuity risk** (multiple cameras at one location, shot/reverse shot, entering or leaving flashbacks), critical transitions or realistic sound effect requirements.
- Estimate time and cost in step 1. Choose transitions in step 4 and enter them in the “Transition” column. Before step 5, confirm positions, facing and camera placement with a white model or overhead blocking diagram. In step 8 use assets according to sound policy and verify licenses.
- The transition library includes occlusion, doorway passage, push-through, continuation, first/last-frame transitions, medium changes, white flashes and match cuts. Check the finished film against the blocking diagram and record actual deviations.
- This requires the most preproduction. For a single 10-second video, skip the white model and borrow only the transition library.

## P4 Code and measurement (source video-director)
- Trigger for code-rendered video (Remotion/HTML/Canvas→MP4), product promos, data stories, explainers or users who value reproducibility and measurable acceptance.
- In step 1 set the clock, continuity, texture and user review points. In step 4 deliver a structured timeline in the project format. In step 9 use available tools to check timeline, loudness, flash frames, frozen frames and the first frame. Conduct an independent screening too.
- Apply FACTS discipline. On-screen numbers, comparisons and “first” claims require source files. After fixes, frame-by-frame diffs outside the repair scope must show pixel identity.
- Applies only to code-rendered video. Unsuitable for model-generated video.

## P5 Product formula (source video-shotcraft)
- Trigger for product/feature promos (apps, tools, physical products) that sell through feature demonstrations.
- In step 2 list demos by function. In step 4 map each selling point to a shot and order by rhythm and emphasis. Select shots from a formula library when available. Establish a style frame first in step 5.
- Demonstrate product functions through shots. Deliver an editable timeline as needed when available tools support project export.
- Limited to product films. Applying formulas to narratives makes them feel like ads.

## P6 Detailed audit (source seedance-2.5-director)
- See P6 in the [selection table](routing-by-situation.md#selection-table) for triggers.
- Apply the strictest asset lock table in step 3 (label | responsibility | effective time | preserve | never inherit). In step 6 follow mode invariants (for continuation distinguish prepend/append and anchor first/last frames respectively, for editing specify “location + target + operation + effective time”). In step 9 audit item by item.
- Use a library of mode invariants and calculate dialogue capacity by duration for each segment.
- Model syntax depends on the target tool. When switching models, keep the lock table and audit method and verify prompt syntax against the new tool.

## P7 Shot specialist (source shot-director)
- Trigger when **the shot itself** is the bottleneck, such as unclear movement descriptions, the wrong camera feel, or a need for shot-by-shot recreation or review.
- Take over only step 4. Choose camera movement by what the audience should feel. Check frequently confused terms such as pan versus truck and zoom versus dolly. Specify subject action, shot size, angle, lens, movement and rhythm constraints per shot. Record movement start and end frames, speed and holds.
- Use three clocks. Give timecode-level review notes in the same shot vocabulary.
- Excludes generation, sound policy and editing. Cannot independently lead a whole film. As primary, use only for a standalone shot design task. Any primary profile may borrow it as a module.

## P8 Illustrated proposal (source xhs-visual-director)
- Trigger for illustrated posts or multi-page image and text layouts, especially when the user wants several directions before finalizing.
- Confirm topic, audience and publishing goal first. If direction is open, offer up to three options, e.g. attracting clicks, encouraging saves or emphasizing visual polish. Once chosen, provide a visual master specifying type sizes, palette, grid, cover and each page's purpose. Finally deliver page-by-page content, layouts and publication copy. With image and layout tools available, you can include rendered images.
- Unify cover and content pages through one visual master.
- Direction proposals require extra confirmation. Go directly to the master when the user supplies a clear style.

## Combination rules to prevent conflicts

- Use only one primary profile and borrow at most two modules. Specify what you borrow and from which step (e.g. “Primary P2, borrowing P3's transition library and P6's lock table”).
- Resolve conflicts by following the primary profile's questioning strategy (never mix P8's many questions with other profiles' minimal questions). Follow the executing profile for prompt language (P2/P6 override general habits, user-finalized wording always wins). QA methods can combine (scripted measurement and visual comparison are compatible). Never combine style-driven shots (P1) with formula selection (P5). Auteur style and product function conflict as selection criteria.
- Borrow mechanisms only (transition library, lock table, three clocks, formula cards). Leave the profile's worldview and default aesthetics behind.
