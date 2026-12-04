# Plan: bizzyboat: record the sidescan's marine_control topics (control/state, control/change)

## Issue

https://github.com/rolker/unh_echoboats_project11/issues/496

## Context

marine_tools#105 moved `garmin_sidescan` onto marine_control. The driver no
longer has `~/state` or `~/change_state`; it serves `~/control/state`
(ControlSet, on change and 1 Hz) and `~/control/change` (ControlValue
commands, event-driven, tiny). Two recording lists still name the retired
topics, so new bags have no commanded-range overlay and debug captures have
no command history. The Issue Review swept the repo: only these two files
are affected.

## Approach

1. `bizzyboat_project11/config/bizzyboat.yaml` (~L952): replace
   `.../garmin_sidescan/state` with `.../garmin_sidescan/control/state`, and
   add `.../garmin_sidescan/control/change` directly after it (host
   direction, owner may veto: the goal says bags keep the operator's
   commands). Update the stale comment ("latched control/status", ~L936-937)
   to say the marine_control state (commanded range, transmit) and the
   operator's commands are recorded, plus the latched `status`.
2. `bizzyboat_project11/scripts/record_sidescan_debug.sh`: `${NODE}/change_state`
   becomes `${NODE}/control/change`; `${NODE}/state` becomes
   `${NODE}/control/state`; the comment at L35-37 names `control/change` as
   the command input.

## Out of scope

Bridging the sidescan controls over udp_bridge (own issue, per #496).

## Verification

- `python3 -c "import yaml; yaml.safe_load(open('bizzyboat_project11/config/bizzyboat.yaml'))"` parses.
- Both lists name exactly the live topics: grep shows `control/state` and
  `control/change` in both files and no remaining `garmin_sidescan/state`,
  `${NODE}/state` or `change_state` in either.
- `bash -n` on the script.
- Run `bizzyboat_project11/test/test_logging_launch.py` (it covers the
  logging launch; the topic lists live in the yaml) and pre-commit if
  available.
