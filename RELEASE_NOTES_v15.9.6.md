# AI Running Coach v15.9.6 — requested and scheduled long-run peaks

The 15.9.5 distribution change could prevent a requested long-run peak from being scheduled even when the runner's weekly settings supported it. It also labelled the requested distance beside the graph without separately identifying the lower scheduled peak. This release fixes the planning and display together.

## Reproduction and result

The reported settings are 20 km/week, 11 km current longest run, 15% weekly growth, five available running days and a 75 km weekly maximum. Using a 6 December 2026 start and 11 April 2027 race date, the corrected actual schedule reaches 26.0 km in week 17, before the two-week taper. This result is tested both without imported history and with three recent uneven sessions of 1.5, 1.5 and 10.8 km. That recent-history fixture verifies that the goal remains reachable when recorded running supersedes the entered baseline.

One generated peak week is 26.0 km long, 11.9 km easy, 16.3 km medium-long, 11.8 km easy and 9.0 km recovery: 75.0 km in total. This is a reproducible synthetic plan using the supplied settings, not an inspection of the user's complete device-local history.

## Planner correction

- The fixed 32% ceiling has been replaced by race- and phase-specific ceilings. For a five-day marathon programme, the share ceiling is 38% in foundation/aerobic weeks, 42% in endurance and 45% in specific/peak weeks. The ceiling does not force the long run to consume that share: the independently projected target, session limits and remaining budget still govern distance.
- Other frequency ceilings are implemented in longRunShareLimit. These are explicit coaching policies, not universal physiological thresholds or guarantees of safety. Non-marathon profiles retain their earlier share policy.
- The rolling session progression ceiling starts from the current declared or observed longest-run baseline. An easier opening prescription no longer erases that baseline. The baseline ages out of the 30-day window; later future sessions must still satisfy rolling progression against the projected sequence. Future sessions remain projections, never completed evidence.
- Weekly maximum, configured growth, recovery reductions, taper, illness-return safeguards, completed-session preservation and manual locks remain authoritative. No weekly setting is increased to manufacture the requested peak.
- Plan engine 11 automatically regenerates eligible future workouts after the updated build loads. Storage keys and schema are unchanged. The fixed opening on-ramp remains removed.

## Chart and settings correction

- The header now labels planned peak, requested peak and longest completed separately.
- The chart shows the actual planned workouts and a distinct horizontal requested-peak reference. The reference line participates in scaling so the requested distance remains visible.
- Both rendering paths use one shared long-run chart model; a later render cannot replace the corrected chart with the old series.
- The green series shows the longest eligible completed run per programme week regardless of its manually assigned type. A physically completed long effort labelled Easy can therefore appear as completed endurance exposure.
- A target shortfall is explained beside the chart, in the Settings target check and after applying settings. Lower mileage, progression/time, pauses or protected sessions are identified as applicable. The request is never presented as a scheduled workout.
- Plan-health and prediction inputs use the generated peak rather than an unscheduled requested distance.

## Validation

All ten relevant suites pass, totaling 607 test cases/check groups:

| Suite | Passed |
| --- | ---: |
| Daily coaching, allocation and peak/chart regression | 83 |
| Weekly review and illness return | 29 |
| Training evidence | 130 |
| Personal adaptive learning | 219 |
| Coach intelligence | 67 |
| Cardiac drift | 12 groups |
| Calibration integration | 25 |
| Calibration UI | 16 |
| Target comparison | 21 |
| Plan timeline | 5 |

New checks reproduce the exact supplied settings and assert that real non-reference workout series reach 26 km. They also test lower weekly limits, prediction inputs, actual completed runs, header wording and both chart renderers. Tests of the actual SVG renderer verify that the planned-line peak meets the 26 km reference when scheduled and remains below it with a visible limiting explanation when not feasible. JavaScript parsing, whitespace checks and flat ZIP integrity are verified.

The calibration and cardiac-drift harnesses include stubs for newly introduced unrelated planning UI dependencies; substantive long-run behavior is exercised through the real planner and renderer in the 83-case suite. Historical migration and rehab suites have pre-existing failures documented in v15.9.5; their unrelated implementation was not changed.

Live browser/device verification was unavailable. The screenshot confirms the previous 15.9.5 build, not installation of this new package. No deployment is performed by downloading the ZIP.

## Coaching context

General marathon planning uses supporting midweek aerobic mileage, progressive long runs, recovery and taper. The implementation is original and does not reproduce a published plan. Exact allocation coefficients are app policies, not externally validated recommendations.

- https://www.halhigdon.com/training-programs/marathon-training/novice-1-marathon/
- https://www.baa.org/races/boston-marathon/info-for-athletes/boston-marathon-training/
