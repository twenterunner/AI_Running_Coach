# AI Running Coach v15.9.5 — balanced weekly running load

The planner allocates the week as a whole instead of reserving an independently progressing long run and leaving the other days whatever remains. For five running days, the long run is limited to 32% of allocated weekly running distance. The four other sessions carry meaningful aerobic mileage, with a larger midweek aerobic session when capacity permits and a shorter recovery run.

## Behavior

- Frequency depends on the total running budget before the long run is allocated. Five available days can now support five balanced runs at 14 km/week instead of a 10 km long run plus a few token runs. Very low budgets still use fewer useful sessions.
- Long-run share ceilings depend on actual scheduled frequency: 55% for two days, 45% for three, 38% for four, 32% for five, 29% for six and 27% for seven. These are explicit product coaching policies, not universal physiological or medical thresholds.
- The share ceiling applies to both the requested weekly budget and the distance actually allocated after workout caps. Unused budget never licenses a dominant long run or an increase in total weekly distance.
- A midweek aerobic run gets a larger allocation than ordinary easy runs when available days and current capacity allow. At 30 km/week, one generated example is Tue 5.0 km easy + strides, Wed 4.9 km easy, Thu 6.4 km medium-long, Sat 4.1 km recovery, Sun 9.6 km long. This is a synthetic example, not a reconstruction of your device data.
- A typical 3–5-day week has at most one demanding session. A progression, specific long run or race rehearsal counts toward that allowance. Additional quality needs at least six running days and 50 km/week; hard sessions are separated by at least two calendar days, including across the weekly boundary.
- The fixed opening on-ramp and its badges are removed. Removing the timed block does not remove current-capacity, short-session, pain, injury, recovery or illness-return safeguards. Quality exposure and current weekly volume govern whether quality is appropriate.
- Long-run projections stay subject to supporting weekly mileage, taper, recovery weeks and progression. A larger requested peak is reported as unsupported when it cannot fit; the app does not force that peak by starving the rest of the week.
- Load reductions also reduce the long-run projection. Recovery weeks cannot create an automatic catch-up jump beyond the recent projected long-run ceiling. A 10% progression ceiling is an existing app policy, not a guarantee of safety.
- Already completed and protected sessions consume the current weekly budget before any remaining distance is allocated. A past or locked long run cannot be shortened retroactively; its existing share may exceed the new ceiling. If protected distance has already exhausted the budget, no additional running is scheduled.
- Plan engine 10 automatically regenerates eligible future workouts on startup. Genuine past sessions, linked completed sessions, manual edits and locked workouts retain the existing preservation rules. Storage schema and keys are unchanged.
- The existing visual layout and colors are preserved.

## Validation

Nine relevant suites pass, totaling 583 cases/check groups:

| Suite | Passed |
| --- | ---: |
| Daily coaching / distribution | 75 |
| Weekly review and illness return | 29 |
| Training evidence | 130 |
| Personal adaptive learning | 219 |
| Coach intelligence | 67 |
| Cardiac drift | 12 groups |
| Calibration integration | 25 |
| Target comparison | 21 |
| Plan timeline | 5 |

Distribution coverage includes 2–7 available days, 6–80 km starting budgets, future training weeks, weekly totals, workout accounting, demanding-session spacing, recent pain, low-volume frequency, unsupported peaks, completed evidence, manual overrides and deterministic rebuilding. Additional smoke checks generate valid plans for 5 km, 10 km, half marathon, marathon, 50 km, 75 km and 100 km configurations.

Two historical suites were also run. Their existing failures reproduce unchanged on v15.9.4: migration-regression-tests.js expects an unrelated 16.1.0/60100 release and passes 10/21; rehab-phase-consistency-tests.js passes 24/28 with the same four existing failures. They were not altered to conceal those failures.

Browser QA was unavailable in this environment. No claim is made about inspection of the user's device-local training history or a live deployment. This is a tested upload package.

## Coaching context

The allocation uses the general principle of spreading aerobic work across a training week, with useful midweek running and separate recovery. It does not copy a published plan or claim that its exact coefficients have external validation.

- Hal Higdon, Novice 2 marathon program: https://www.halhigdon.com/training-programs/marathon-training/novice-2-marathon/
- Boston Athletic Association training guidance: https://www.baa.org/races/boston-marathon/info-for-athletes/boston-marathon-training/
