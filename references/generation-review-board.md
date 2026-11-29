# Generation Review Board — four independent reviewers after every generation

Load this file **every time a generation comes back**: a keyframe or character sheet, a video take, an extended clip,
a music cue, a rough cut, a locked cut, a graded master. Nothing enters `SELECT`, the timeline or the master without a
board verdict in `production/reviews/`.

This file owns the *process*. It does not restate checks or failure codes. Checks live in
[qc-checklist.md](../assets/qc-checklist.md) (G-rows per clip, Q-rows per sequence). The F1–F19 taxonomy and repairs live
in [failure-modes.md](failure-modes.md). Reviewers cite rows and codes; they never invent new ones.

## Why a board

A single reviewer, especially the one who wrote the prompt, sees what it intended, not what is on screen. AI footage
fails in four independent ways, and each needs a different kind of attention:

| Reviewer | Watches for | QC rows | F-codes it may raise |
|---|---|---|---|
| **R1 Vision-logic** | Physical and logical impossibility *inside* the frame: a limb passing through a solid object, contact without touch, objects floating, a flame burning sideways in still air, a crack that heals, smoke that runs backwards, a hand-off with no hand, cause before effect. **Material truth:** every object behaves like the real thing it is made of (a match flame grows out of the sulfur head with no wick, wood splinters and does not bend like rubber, paper tears and does not stretch), judged against the bible's real-object anchors and the user's reference images. **Copied marks:** any watermark, sparkle, badge or logo copied from a reference image into the generation is a BLOCKER (if it appears, move the mark away from frame centre in the reference — never erase it) | G2, G3, G5 | F3, F4, F5, F9, F10, F11, F13, F14, F19 |
| **R2 Consistency** | The *same* character, prop and world in every shot: silhouette, proportions, identity marks (e.g. the Hero's knot, the Giver's split), materials, wardrobe or wrap, the head/flame state the shot plan demands, the age stage, palette and grain; for voiced films the *same voice* (timbre, pitch range, accent) | G1, G6, Q1, Q4 | F1, F7, F12, F15, F16 |
| **R3 Scene-angle (spatial continuity)** | A new angle on the same moment shows the *same* space: what sits left and right of the character, the walls, props and background, light direction and colour, time of day, character positions and facing, the 180° line, eyelines, direction of travel, the end state of shot N against the start state of N+1 | G4, Q1, Q3 | F6, F7, F12, F17, F19 |
| **R4 Sound** | Audio is correct for the scenario and in sync with picture: Seedance foley matches the visible action and material, ambience matches the space, the Suno cue follows the music brief (function, instrumentation, tempo, shape, `must_not`), silence where the plan says silence. After montage: every hit lands on its frame, cues enter and exit on the planned beats, no tone change at a splice, loudness is in range | Q5, the sound plan, the music brief | F15, F18 |

The board is **four independent reviews**, not one review with four headings. Independence is the point.

## When the board sits — and who sits

| Generation event | R1 | R2 | R3 | R4 | Notes |
|---|---|---|---|---|---|
| Character sheet / design image | ✔ | ✔ (against the bible and the user's refs) | — | — | Approval by the user still required (C12) |
| Keyframe / first or last frame | ✔ | ✔ | ✔ if another frame of the same scene exists | — | Gate 1 passes first |
| Video take (Seedance, with native audio) | ✔ | ✔ | ✔ against its neighbours in the shot plan | ✔ | The main case |
| Extend / continuation | ✔ | ✔ | ✔ (seam) | ✔ (seam) | F18 at the join |
| Music cue (Suno) | — | — | — | ✔ | Also checks the brief and the share budget |
| Rough cut / scene assembly | ✔ (spot) | ✔ | ✔ | ✔ **sync pass** | Gate 3 rows Q1–Q6 |
| Locked cut after sound mix | — | ✔ | ✔ | ✔ **sync pass** | Frame-accurate sync |
| Graded master | — | ✔ (look, anchor tone) | ✔ (light continuity across cuts) | ✔ (final mix) | After `grade.py`, before delivery |

## Inputs — build the evidence pack first

Reviewers cannot watch a video or hear audio. They judge **evidence**, so the pack must be complete and dense:

```bash
python scripts/review_prep.py clip  production/takes/SH12_v03.mp4 --out production/reviews/SH12_v03/
python scripts/review_prep.py pair  production/takes/SH11_v02.mp4 production/takes/SH12_v03.mp4 --out production/reviews/SH12_v03/pair_SH11/
python scripts/review_prep.py sync  production/cuts/act2_rough.mp4 --cues production/cue-sheet.csv --out production/reviews/act2_rough/
python scripts/review_prep.py still production/keyframes/SH12_v02*.png --out production/reviews/SH12_kf_v02/            # keyframes, plates
python scripts/review_prep.py still production/refs/CHAR-hero_v01*.png --views 4 --out production/reviews/CHAR-hero_v01/  # turnaround sheets
```

- **`clip`** writes:
  - `meta.json`: duration, fps, resolution, audio streams;
  - `first.png` and `last.png`;
  - `sheet_*.jpg`: contact sheets at 4 fps, plus 8 fps for clips ≤ 5 s;
  - `motion.csv`: per-frame motion energy and scene-change scores, for jumps, morphs and flashes;
  - `wave.png` and `spectrum.png`;
  - `audio.json`: integrated loudness, true peak, silences, onset times.
- **`pair`** writes the last frame of shot A beside the first frame of shot B, and both contact sheets, for R3 and R2.
- **`still`** writes, per image, `full.jpg` (≤ 1600 px wide) and, with `--views N`, `view1.jpg`…`viewN.jpg`, each
  crop centred on one figure of a turnaround sheet. It also writes one `meta.json` for the batch (source paths, sizes,
  crop spans). Use it for every character sheet, location plate and keyframe.
- **`sync`** lists audio onsets against picture events (cuts and motion peaks), with the offset in frames. With
  `--cues` it also checks each planned cue entry and exit against the cut.

Each reviewer also gets the **spec** it judges against:
- the shot plan row and its prompt;
- the bible's invariant clauses;
- the flame/head state table;
- the neighbouring shots' selected frames;
- the sound plan and music brief;
- the user's reference images.

Reviewers get the spec and the evidence, **never the generator's opinion** of the take.

**The spec is not the ceiling.** The prompt and the bible are written by the same director whose blind spots the
board exists to catch. A reviewer therefore also judges every frame against two references the spec cannot
overrule:
- the real object the thing is made of;
- the user's reference images.

A wick on a match head is a defect even when the prompt asked for "a flame rising from the top". When the spec
wording invites the defect, the reviewer tags the finding **`SPEC-DEFECT`** and quotes the wording. The director then
fixes the bible or the prompt, not only the take.

**Severity floor for recurring elements.** A material-truth or identity defect on something that recurs (a
character's head, a signature prop, the film's light source) is at least **MAJOR**, even when it is small in this
frame, because the selected frame becomes the reference for every later shot. When severity is uncertain, the
reviewer asks: "would this look wrong to someone who has held the real object?" If yes, it is MAJOR.

## How to run it

**Claude Code:** spawn the four reviewers **in parallel** as fresh subagents, with one message and four Agent calls.
Each brief contains:
1. its role and scope from the table above, and the rule that it reports only within its scope;
2. the paths to the evidence pack and the spec files;
3. the QC rows and F-codes it may cite;
4. the required output format (below);
5. the rule that every finding names a **timecode or frame file** and a **visible observation**. A finding without
   evidence is discarded.

**An agent without subagents:** run four separate passes, one reviewer at a time. Re-read only that reviewer's spec
before each pass. Do not carry conclusions between passes.

Reviewers do not regenerate and do not edit prompts. They report.

**Batches.** Image tools return several candidates per run.
- The board reviews the batch as **one generation event**: one evidence pack (`still` over all candidates) and one
  set of reviewers.
- Each reviewer scores and recommends **per candidate**, and the verdict selects at most one.
- The three-strike count is **per batch**, not per candidate.

**Budget the board.** Reviewer runs scale with shots × generations × rounds × reviewers. A 60-shot film reviewed on
keyframes and takes, with one to three rounds each, runs to several hundred reviewer runs. Plan that in the
schedule, not after it. R3 is n/a on a keyframe or plate until another frame of the same scene exists. Never drop a
reviewer the table above requires to save time.

## Output — one file per reviewer, one verdict per take

Write to `production/reviews/<shot>_<take>/R1.md … R4.md` using
[review-report-template.md](../assets/review-report-template.md). Each finding has:
- the row and code (e.g. `G3 / F14`);
- the timecode or frame file;
- the observation;
- the severity: `BLOCKER` | `MAJOR` | `MINOR`;
- the suggested fix level (L1–L7).

The director (you) then writes `production/reviews/<shot>_<take>/VERDICT.md`.

### Verdict rules

1. Any **BLOCKER** from any reviewer means **REGENERATE** or **REDESIGN**. Blockers are the list in
   [qc-checklist.md](../assets/qc-checklist.md) § Blockers, plus:
   - a vision-logic impossibility a viewer would notice on one viewing;
   - a spatial contradiction across a cut;
   - audio that contradicts the picture.
2. No blocker → score Gate 2 (clip) or Gate 3 (sequence) from the reviewers' row scores.
   - Clip: **≥ 80 SELECT**, 65–79 SELECT-WITH-EDIT-FIX (the fix written into the edit timeline), < 65 REGENERATE.
   - Sequence: ≥ 85 to deliver.
   - **Winner standard for hero shots** (pivot, midpoint low, final image, every shot listed as a hero shot): ≥ 90
     and zero MAJOR findings.
3. Two reviewers disagree on the same frame → the stricter reading stands, unless the director re-inspects the frame
   at higher density and writes the reason in the verdict.
4. Repairs follow [failure-modes.md](failure-modes.md): collect every code, find the shared root, start at the lowest L
   level, and change **one** thing per retry.
5. **Three strikes:** after the third failed take of one shot, stop prompting. Re-plan the shot (split it, simplify the
   action, change the angle, or hide the impossible moment with a cut, per C5). Tell the user.
6. Log the verdict, the take, the codes and the fix in `production/log.md`, in the same turn.

## Limits — say them, don't hide them

- **Audio is measured, not heard.** R4 can prove timing, loudness, silences, onsets, spectral content (e.g. a cello
  range, no vocal formants) and cue length. It **cannot** prove that a melody is moving or in tune. Every music cue and
  the final mix therefore also need **the user's listening approval** before lock. Ask for it explicitly.
- **Voice identity** across shots is checked through measurable proxies (pitch range, spectral centroid, speaking rate)
  plus the user's listening approval. This film is wordless, so this applies only if a voiced shot is ever added.
- **Frames, not motion.** Contact sheets can miss a 2–3 frame glitch. For any shot with contact, hands, flame transfer,
  extinguishing or a reflection, R1 must also inspect the 8 fps sheet. Re-run `clip --fps 12` around any suspected
  moment.

## Anti-patterns

- Reviewing your own take in the same breath you generated it.
- "Looks good" without frame references.
- Passing a take because the deadline is close. Blockers are not negotiable against schedule; everything else is.
- Fixing a vision-logic error in the grade, or a spatial error with a crop that changes the composition the next shot
  depends on.
- Approving music from its prompt rather than its measurements and the user's ears.
