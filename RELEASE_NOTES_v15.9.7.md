# AI Running Coach v15.9.7 — half-marathon peak and current-capacity inputs

The reported event is 21.1 km. The earlier 15.9.6 fix was tested principally as a marathon, while the half-marathon branch retained the old 32% five-day ceiling. The live 15.9.6 app was fetched and verified byte-for-byte identical to the tested upload package, confirming that this was a missed profile path rather than a stale download.

## Exact reported setup

- Event distance: 21.1 km (Half marathon).
- Current weekly distance: 25 km.
- Current longest run: 11 km.
- Maximum weekly distance: 85 km.
- Maximum weekly growth: 15%.
- Requested peak long run: 26 km.
- Taper: 14 days; five available running days.
- Reproduction dates: 6 December 2026 start and 11 April 2027 event, matching the 19-week chart and earlier stated race date.

The corrected generated plan schedules an actual 26.0 km long run in week 17. Tests repeat this with incomplete recent logs, an older completed 10.8 km run and a 0.85 training-load overlay. The low-load case still reaches the requested 26.0 km peak while respecting the reduced weekly budget. Those fixtures are synthetic and are not represented as the user's complete saved training history.

## Three interacting fixes

1. Half-marathon allocation now uses the endurance policy. For five days, ceilings are 38% in foundation/aerobic weeks, 42% in development and 45% in specific/peak weeks. Half-marathon development is recognized as the counterpart of marathon endurance. The 5 km and 10 km allocation policy is unchanged. The configured event remains 21.1 km.
2. A current athlete-entered weekly/longest-run baseline is no longer silently lowered solely because imported run history is incomplete. A declaration is current for 28 days after its recorded update, or after the programme-start date for older saved settings without that metadata. Repeated recent evidence can still raise it. After 28 days, repeated recent evidence can lower an old baseline. Current pain or rehabilitation takes priority over this declaration floor. A declaration never creates completed activities or adds completed mileage.
3. A recovery/load reduction adjusts the current long-run anchor, then progression works toward the requested future peak. The same present-day reduction is not multiplied into every future long run, permanently lowering the endpoint. Weekly distance limits, progression, recovery weeks, taper and actual symptom restrictions remain authoritative.

When weekly or longest-run inputs are changed, their declaration date is stored in the normal settings backup. After an unchanged baseline becomes stale, Save settings offers a concrete confirmation preview so the user can reaffirm those values without fictitiously editing kilometres. A shoe-only change does not refresh running capacity.

## Traceability in the app

The Progress notice and Settings target check identify the event profile and the starting weekly/longest-run basis actually used. The existing separate requested target, generated peak and completed longest-run displays remain. The plotted blue line is actual generated workout distance; the gold line is only the requested target. Unsupported targets still receive a limiting explanation.

Plan engine 12 regenerates eligible future workouts when this build loads. Storage keys and schema are unchanged. Existing completed history, linked sessions and manual locks remain protected. The fixed opening on-ramp remains removed.

## Validation

All ten relevant suites pass, totaling 618 cases/check groups:

| Suite | Passed |
| --- | ---: |
| Daily coaching, distribution, exact half-marathon setup and SVG charts | 91 |
| Weekly review and illness return | 29 |
| Training evidence | 130 |
| Personal adaptive learning | 219 |
| Coach intelligence | 67 |
| Cardiac drift | 12 groups |
| Calibration and dated capacity settings | 28 |
| Calibration UI | 16 |
| Target comparison | 21 |
| Plan timeline | 5 |

The half-marathon regressions explicitly supply 21.1 km and the full reported limits. They test incomplete history, reduced training load, starting basis, the real scheduled series reaching 26 km, and the actual SVG blue-line peak meeting the requested reference. Further checks cover declarations that are fresh, stale, future-dated, reaffirmed unchanged or overridden by current symptoms, and ensure no completed runs are invented.

JavaScript parsing, whitespace and ZIP integrity checks pass. Historical migration and rehabilitation suites retain previously documented unrelated failures and were not altered to conceal them.

Browser QA remains unavailable: the installed Chromium launcher has no browser binary, and the cloud browser could not connect to the workspace preview. The release is verified through the real planner functions, settings integration and SVG renderer with synthetic fixtures; it is not claimed to have been tested against the user's full device-local backup.

The share coefficients and declaration window are explicit application policies, not universal physiological thresholds or guarantees of safety. Future distances are conditional projections that must be reviewed as real training is recorded.
