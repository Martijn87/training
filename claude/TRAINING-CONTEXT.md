# TRAINING CONTEXT — Mardy

Read this every session. Do not duplicate it into the project instructions.
Current as of **v1.30 · PROGRAM-REV `2026-11-27-benchladder-5konly`**.

Hybrid athlete. 3 gym sessions a week (Upper A · Lower · Upper B) plus running.
**From wk 15 (30 Nov) the running week is THREE runs to the end of December and
FOUR from January**, his instruction of 27 Nov — see "Running structure as of
v1.30" below. **The only running goal is a faster 5K.** There is no marathon
goal and no Marathon-Revolutie week; both were removed at v1.30.

## Measured, 15 Sep 2026

**All-out 5K: 23:43** (4:45/km), run in the week-4 trial slot, on schedule.
That is **VDOT 40.8**, which gives: easy 5:46–6:38, marathon 5:12,
threshold 5:01, interval 4:37, rep 4:15.

**The wk 12 trial (11 Nov) was not run — he was ill.** So 15 Sep remains the
last measured 5K, and the next measurement is the **wk 20 race**.

## Paces — his own chart, supplied 16 Nov 2026

**These supersede every derived pace. His instruction: "Base my running pace on
the added picture."**

| | /km | /mile | /400m | RPE |
|---|---|---|---|---|
| 5K race pace | **4:36** | 7:24 | 1:50 | 8 |
| 10K race pace | **4:51** | 7:48 | 1:56 | 7 |
| Threshold | **4:55** | 7:55 | 1:58 | 6 |
| Marathon | **5:24** | 8:41 | 2:10 | 4 |
| Long run / easy | **6:06** | 9:49 | 2:26 | 2 |

4:36/km implies a **23:00** 5K, against the 23:43 he last measured on 15 Sep.
These are his numbers and the plan is written to them; nothing is interpolated.
The long-run pace is also the **converter**: every session prescribed in minutes
derives its distance from the pace written on that session.

**This clears the standing sub-25:00 5K milestone.** It is still listed as a
goal and should be retired — B22. The milestone editor works as of v1.23, so
he can now do it himself.

**Season goals, stated 5 Oct: a 22:30 5K and a 120 kg bench press.** Those two,
and nothing else. **The stale `Marathon sub-4:00` chip and the duplicate
lean-mass chip were removed from `GOALS` at v1.30.** An editor so he can change them
himself is **not yet built**.

**Superseded at v1.29.** The v1.24 three-tier pace ramp is gone; weeks 13–20
carry his chart's paces, flat. The app still re-anchors its *verdicts* the
moment a time is entered on the week view, and the wk 20 race is now the only
place left to enter one.

## Running — primary goal is a faster 5K

**Goal is sub-20:00 long term** (stated 15 Sep, supersedes ~22:30). **The
working target is 22:30, stated 27 Sep.** **B26 is SETTLED at v1.30**: the wk 20
race carried `target 22:45` against this file's 22:30 and the goal chip's
sub-22:30. Two against one, so the plan now says **22:30**. Standing milestones:
sub-7:00 mile, sub-2:00 half.

**There is no full-marathon goal.** Dropped 30 Aug 2026. Do not reintroduce one
or treat marathon preparation as a design driver.

**Heart rate, confirmed 15 Sep:** easy runs stay **below 130**, the long run may
go **up to 137**. Both numbers are written on every session and the app has read
them per-session since v1.20. Do not collapse them to one Zone 2 ceiling.

**The hard sessions state no band of their own**, so they fall back to the zone
model — and since v1.28 they fall back to it with the *right session kind*
behind them, which is Z4 rather than Z2. That makes **B31** (is 183 really his
max?) load-bearing again rather than decorative.

## Running structure as of v1.30 — his instruction, 27 Nov

**"Combine that with running three times a week until the end of december, and
per januari, 4 times a week... build up the volume SLOWLY."** And:
**"let go of all the marathon training etc. I purely want to focus my running on
a faster 5k."**

| | Tue | Wed | Fri | Sun |
|---|---|---|---|---|
| **wk 15–20 · Dec** | — | hard | hard | long run, by TIME |
| **wk 21–23 · Jan** | easy, 22–25 min | hard | hard | long run, by TIME |

**Three runs in December is achieved by removing the Tuesday slot, not by
marking it optional.** That slot was always the bench day's run; dropping it is
what protects the ladder. The fourth run returns at wk 21 at 22 minutes and
grows — adding it at its old 40 minutes would have been a +20% week in one step.

**Weeks 21–23 invert to Wednesday THRESHOLD / Friday INTERVALS.** Week 20 is
race week and carries no hard Friday, so leaving Wednesday as the interval would
have run two interval sessions back to back across it. The alternation rule is
his; which day holds which session is not pinned, and the gate no longer pins
it.

**The long run is prescribed in MINUTES and capped at ≤130 bpm**, the same band
as the easy run (B19). It is never prescribed in kilometres.

**Weekly totals wk 15–23:** 30.4 · 27.4 · 31.4 · 31.0 · 26.6 · 20.1 · 29.0 ·
31.5 · 27.7 km. No build week steps more than +10%; wk 16 and wk 20 are
deloads; **both bench weeks (19, 23) run less than the week before them**, which
the gate asserts.

**Time trials are gone** (16 Nov). The 5K RACE in wk 20 — **Sun 10 Jan 2027,
target 22:30** — is the only measurement in the plan and the thing every pace
should be re-anchored to the moment he enters a time.

**The Marathon-Revolutie preview week is GONE** (v1.30). Week 21's four
`[MR · …]` sessions, the `10K TT — Marathon Revolution gate` milestone and
`phaseLabel`'s week-21 special case were all removed. **B48 closed with it** —
the +23.9% step went with the week that caused it. The gate's MR parsing is
deliberately kept; see the v1.30 changelog entry.

## Superseded: the v1.27 structure (two hard, two easy)

Kept so a future session does not "restore" it. Weeks 7–12 ran Tue easy / Wed
TEMPO / Fri INTERVALS / Sun long easy, four runs, with the easy runs on a
+0.5 km-a-week ramp from v1.26 and quality paces on v1.24's three tiers. All of
that ends at wk 13. **Weeks 1–12 are history and must not be edited** — the
logger reconciles saved exercises by name.

## Superseded: the v1.28 wk 19 / wk 20 step-back

v1.28 trimmed wk 19's long run to 14.5 km and wk 20's to 13.5 km so the 120 kg
attempt week was not the block peak. **Both weeks were rewritten at v1.29** and
those distances no longer exist: wk 19 is a 60-minute long run and wk 20 is the
race. **The principle it protected still holds and is still gate-asserted** —
the attempt week must not run more than the week before it, and must not be the
block peak. Under the new plan wk 19 runs 35.5 km against wk 18's 39.3, which
satisfies it without a trim.

## Superseded: the v1.26 easy-run ramp

**His instruction on 30 Sep** — "Put this week at 5k, and build it up maybe 0.5k
per week per run" — governed weeks 6–12 and **ended at v1.29**. From wk 13 there
is one easy run, it is optional, it is 40 minutes every week, and it does not
ramp. Kept here so the ramp is not reinstated by a future session reading the
old instruction as standing.

⚠ **B28 — the long-run share.** Measured at v1.29 for wk 13–20: 29.1 · 35.8 ·
35.4 · 28.4 · 38.6 · 37.7 · 27.6 · 29.1%. Better than the 36–41% the v1.26 ramp
produced, and still above the 30–35% ceiling on the four 80/90-minute weeks.
Arithmetic, not opinion; his call whether the ceiling or the long run moves.

## Strength — bench 120 kg on 26 January 2027

Squat 160 · Deadlift 190 (goal 200, **parked** — see legs below) · Bench: he
states **~112.5 kg** (27 Nov). Long-term 125+.

**Shoulder health is a stated constraint on pressing volume and intensity.**
Paused bench **replaced** the Incline DB Press rather than being added to it,
because adding it would have meant three weekly pressing exposures.
**Keep that principle — do not stack pressing.**

**v1.30 found that the metcons had been breaking it every week.** The finishers
prescribed Dips, Push-Ups, Close-Grip Push-Ups, DB Floor Press and Man Makers —
a third, fourth and fifth pressing exposure — and nothing counted them. All
metcons are removed for this block at his instruction, and a gate check now
bounds every pressing movement on both upper days.

### The ladder, restarted 27 Nov at his instruction

**His words: `5x5x90kg, 4x4x95kg, 3x3x100kg, 2x2x105kg, 1x115kg`, then 120.**

| wk | Tue | step | implied 1RM | % of 120 |
|---|---|---|---|---|
| 15 | 1 Dec | 5×5 @ 90 | 105.0 | 87.5 |
| 16 | 8 Dec | 4×4 @ 95 | 107.7 | 89.7 |
| 17 | 15 Dec | 3×3 @ 100 | 110.0 | 91.7 |
| 18 | 22 Dec | 2×2 @ 105 | 112.0 | 93.3 |
| 19 | **29 Dec** | **1×115 TOP SINGLE** | 115.0 | **95.8** |
| 20 | 5 Jan | deload 3×5 @ 80 | — | — |
| 21 | 12 Jan | 2×2 @ 107.5 | 114.7 | 95.6 |
| 22 | 19 Jan | **1×117.5 rung** | 117.5 | **97.9** |
| 23 | **26 Jan** | **🎯 1×120 ATTEMPT** | | |

**The 29 Dec 115 is a TOP SINGLE, not an attempt — and this matters.** He asked
for it as an attempt. The gate refused, correctly: **wk 11 already attempts
115**, attempts must climb, and a fourth attempt breaches the A7 ceiling of
three. The bar on his chest on 29 Dec is unchanged. Only the classification is.
**Do not "restore" it to a PR attempt** without removing one of the historical
attempts, which cannot be done — weeks 1–14 are history.

**Other pressing gives way as the ladder climbs.** Military Press holds through
the 5×5 and 4×4 weeks, drops to 2×5 at the 3×3, and is absent from the 2×2, the
single and the attempt. Paused bench thins to 2×3 and is absent in both single
weeks. The overhead tricep extension became a **rope pushdown** (less shoulder
flexion under load); the BB Row became a **chest-supported row**, off the hinge
day.

**The design principle to protect is unchanged:** never jump from ~86% training
work straight to a ~105% attempt. There must be a trained rung at 92–97% first.
The 120 stands on two — 115 on 29 Dec and 117.5 on 19 Jan.

**Three attempts is the ceiling** (A7), and the plan now holds exactly three:
112.5 (wk 7), 115 (wk 11), 120 (wk 23).

## Legs — maintenance only, RPE 6–7, never higher

**His instruction, 27 Nov: "legs training should always be at rpe 6-7, never
higher. keep it simple, dont go heavy, just maintenance mode."** And: **"the
deadlift and squat should alternate over the weeks. one week is regular squat
and rdl, and a hip exercise and lunges. the other week is sumo dl, front sq,
hip ex and lunges."**

| | Week A (odd wks) | Week B (even wks) |
|---|---|---|
| squat | Back Squat 3×5 @105 | Front Squat 3×5 @70 |
| hinge | Romanian Deadlift 3×8 @100 | Sumo Deadlift 3×5 @125 |
| hip | Hip Thrust 3×12 | Hip Thrust 3×12 |
| lunge | Walking Lunges 3×10 each | Walking Lunges 3×10 each |

**RPE governs, the kilos are a suggestion.** Above a 7 on the day, the load
comes down. A gate check reads the RPE off each loaded lower-body line and goes
red above 7 — it does **not** hold a copy of his one-rep maxes, because a
constant naming one of his numbers is a copy and it drifts.

**This removed a real defect.** The old wk 19 — labelled "Unload week — attempt
day" — prescribed **Back Squat 5×5 @120**, 75% of max and the block's heaviest
squat, two days after a maximal single.

**The front squat has no recorded max.** It states a starting point and is set
on feel; the gate exempts a line that says so in as many words. **Get a number
from him and write it in.**

**This parks the 200 kg deadlift.** Sumo at 66% for nine weeks maintains it and
builds nothing. Correct trade for a bench block, but a trade.

## Upper body — rebuilt at v1.23 for the bench

Measured across 21 weeks before the change: back 15.0 sets/week, chest 12.0,
triceps 7.0, biceps 6.7, shoulder press 4.0, rear delt 3.0, **medial delt 0.0**.
No close-grip, dips, floor press or incline anywhere in the plan.

Four set-neutral swaps, **weeks 6–21**:

| | was | now |
|---|---|---|
| Upper A | Rope Pushdown / Skull Crusher in a triceps superset | **Close-Grip Bench**, beside the presses |
| Upper B | Pullover Machine 3×12 | **Lateral Raise** |
| Upper B | first biceps exercise 4×10 | 3×10 — funds the fourth lateral |
| Upper A | Military Press 4×6 every week | **waved** 4×8 / 4×5 / 3×6 by cycle position |

After: medial delt 0 → 3.8, shoulders 7.0 → 10.3, back 15.0 → 12.0, biceps
6.7 → 6.0, total sets per week unchanged. **Close-Grip Bench loads are the
week's paused-bench load − 7.5 kg** (3×6 at −5 more on unload and deload weeks);
Military Press waves 45→50 on 4×8 weeks and 52.5→57.5 on 4×5 weeks. Both were
assigned rather than agreed and are one line each to change.

**Chest day lost its row at v1.26 (his instruction — "I am neuromuscularly
drained at the end of the session").** `BB Row` / `Cable Row` moved from Upper A
to Upper B beside `Seated Low Row`, weeks 6–21. Back volume is unchanged at 8 row
sets a week — the sets moved, they were not deleted. **Face Pulls stay on Upper
A**; they are the shoulder constraint, not the back exercise.

**Finishers, rebuilt at v1.26 on both days.** Chest day rotates four chest+core
pieces, all lockout-biased (close-grip push-ups, DB floor press, dips,
feet-elevated push-ups) because that is where 120 fails. Upper day 2 now has one
too — KB swings, man makers and burpees, rotating — which it never had. **Every
man-maker line says "clean to the shoulders — nothing overhead"**: Upper B
already presses, and a third overhead exposure is what the shoulder constraint
exists to stop. **On the three attempt weeks the chest-day finisher is core
only.** That last one was a judgement, not his instruction, and is one line per
week to reverse.

**Still open and his to answer (B23):** whether to add ~3 triceps sets back on
Upper B, and whether to pull the accessory rep ranges down from 12–20 into 6–10.

**Weeks 1–5 were not touched and must not be.** Weeks 1–4 are logged and week 5
was in progress on 27 Sep. The logger reconciles saved exercises **by name**, so
renaming an accessory in a week he has already logged reports his own work as
removed from the plan. Any restructure starts at the next unlogged week.

**Accessory rotation (v1.21).** Three blocks — A = wk 1–8, B = wk 9–16,
C = wk 17–21. Main lifts unchanged; one movement per pattern rotates per block.
**Face Pulls and Band Dislocates never rotate** — they are the shoulder
constraint, and Band Dislocates stays the first line of Upper B.

⚠ **Block B's leg day — the count in this file was wrong and is corrected.**
It claimed FOUR loaded squat/hinge patterns. Measured across all eight block-B
weeks, `Split Squat 3×10` is written **bodyweight**, so block B carries
**three** loaded patterns — Back Squat, Sumo, RDL — the same as blocks A and C.
What actually changed is the one swap B20 recorded: **Hip Thrust → RDL**, a
supported hinge replaced by a spinally loaded one, in a session that already has
Back Squat 5×5 and Sumo 5×5. Block B runs to 7–13 Dec. Nordic Curl and Leg Curl
are straight swaps and both are in the picker. **B39, open — watch the lower
back.**

## Deliberate decisions — do not "optimise" these away

- **Week 1** is history. **Week 2** is his 3-run cutback, handled as a
  `programOverrides` change, not a plan edit.
- **Week 21** is a Marathon Revolutie preview with its own rules in the text —
  "never further than 14 km", "two runs a week at marathon HR". Never rescale it
  mechanically.
- **Week 3's easy split is 7.4 / 7.4**, not his original 6.8 / 6.0. He has been
  told and can reverse it.
- **The running step-back in the attempt weeks exists at wk 19 only.** This
  entry previously claimed week 11 had one. It did not — measured 19 Oct, wk 11
  runs 37.3 km against wk 10's 36.8. v1.28 created the wk 19 one at his
  instruction and left wk 11 alone. **Do not restate the old claim: check it.**

## Influences

Fergus Crawley, Nick Bare, Marathon Revolutie.

## Open with him — see BACKLOG for the full statements

- **B39 / B20** — **the live one.** Block B's leg day, four loaded squat/hinge
  patterns, started 19 Oct. Leave it and watch the lower back, or swap the RDL
  for Nordic/Leg Curl. One word.
- **wk 21 steps +23.9%** out of the new block. New at v1.29, unanswered.
- **B26** — the plan says the 5K target is 22:45, this file says 22:30. The
  wk 20 race carries 22:45 because that is what the plan already said. One line
  settles it.
- **B34** — `regression.mjs --state` still does not exist. v1.28 showed a
  scheduled run cannot cheaply reproduce the gate at all.
- **B35** — a milestone or PR edit made offline can be erased by an older
  snapshot. The same bug `resolvePlanned` had at v1.11, in two more places.
- **B30** — he was ill for the wk 12 trial, so the last measured 5K is still
  15 Sep. The next is the **wk 20 race**. And if he never entered the 23:43 on
  the wk 4 trial card, the app's own anchor is running on nothing:
  **Home → wk 4 → trial card → 23:43.** One field.
- **B28** — the long run is 35–39% of the week on the four 80/90-minute weeks.
  Re-measured at v1.29.
- **B36** — the service worker has no timeout on the shell fetch. Needs a
  number: 1.5 s, 2 s, or leave it.
- **B31** — is 183 really his max? Now load-bearing again: since v1.28 the hard
  sessions are judged against Z4, which is a percentage of that number.
- **B23** — whether to add upper-body volume (triceps, rep ranges, a third
  bench exposure). He said "I feel I can do more".
- **B24** — mostly closed by v1.27. What is left is the long run's distance,
  which is B28.
- **A6** — the 3-run rewrite, largely overtaken: he has run four since wk 6.
- **A3** — placing the fast mile and fast 5K "fun races".
- **B22 / B13** — stale goals and milestone dates. The editor works, so these
  are his to fix in Settings in two minutes.

**Closed at v1.28:** B32, B33, B37 (the slot-name class, all nine call sites)
and the wk 19 / wk 20 half of B38.

**At v1.29:** the running block wk 13–20 was rebuilt on the 8-week plan he
chose; the app learned to read a run prescribed in minutes; and a **tenth**
instance of the slot-name class was found and fixed — `getGoalAnchors` scanned
the quality slot alone for the trial target, so moving the goal race to Sunday
silenced Goal 2 entirely.
