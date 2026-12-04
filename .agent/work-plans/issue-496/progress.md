---
issue: 496
---

# Issue #496 — bizzyboat: record sidescan marine_control topics

## Issue Review
**Status**: complete
**When**: 2026-12-04 09:26 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)

**Issue**: #496
**Comment**: not posted (host-opened issue; findings recorded here only)
**Scope verdict**: well-scoped

### Summary

Config-only change: two recording lists still name the retired `garmin_sidescan` `state` / `change_state` topics.

**Verified against marine_tools origin/jazzy (f55df61, PR 105 merged):** `garmin_sidescan/node.py` no longer has `~/state` or `~/change_state`. It creates `ControlServer(self)` and binds `transmit` and `range_m`. marine_control_py `ControlServer` defaults to `~/control/state` and `~/control/change`, with a 1 s heartbeat. The state QoS is RELIABLE and VOLATILE, so a recorder needs no latched-QoS handling. The driver still publishes `~/status` and `~/transmitting` (both latched), `nadir_depth`, `water_temperature`, and the `debug/raw*` topics. It also still offers the `~/set_transmit` service. The topic names in the issue are correct.

**Repo sweep for other references to the retired topics:** only the two files the issue names.
- `bizzyboat_project11/config/bizzyboat.yaml` L952 (`.../garmin_sidescan/state`; stale comment at L936-937).
- `bizzyboat_project11/scripts/record_sidescan_debug.sh` L40 (`change_state`) and L49 (`state`); comment at L35-37.
- No hits in launch files (`sidescan_launch.py` passes only params), the udp_bridge sender, `retrofit_sidescan_bag.py`, `temp_sound_speed.py` or other scripts. The `change_state` hit in `docs/bizzyboat_deployment_log.md:1499` is the nav2 lifecycle service, which is unrelated.

### Scope Assessment

Well-scoped; no scope change. Two small additions are optional and do not widen the issue.
- `record_sidescan_debug.sh` also lists `/transmitting`, which still exists, so it needs no change.
- Per the issue's own note, the udp_bridge gap for `control/state` and `control/change` stays out of scope.

### Principle Alignment

| Principle | Status | Notes |
|---|---|---|
| Change includes its consequences | OK | Comments at yaml L936-937 and in the script (L35-37) must be updated together with the topic names |
| Human control and transparency | OK | No behavioural change beyond what gets recorded |

### Action Items

- [ ] Replace `.../garmin_sidescan/state` with `.../garmin_sidescan/control/state` in `bizzyboat.yaml` and fix the stale comment.
- [ ] Update `record_sidescan_debug.sh`: `change_state` becomes `control/change`, `state` becomes `control/state`, and the comment follows.
- [ ] Consider also recording `.../control/change` in the bag, since the operator's commands are part of the issue's goal. The issue lists only `control/state` for the yaml, so confirm the intent in plan-task.

## Plan Authored
**Status**: complete
**When**: 2026-12-04 09:40 -05:00
**By**: Claude Code Agent (claude-sonnet-5-5)

**Plan**: `.agent/work-plans/issue-496/plan.md`
**Branch**: feature/issue-496
**Phases**: single

Resolves the Issue Review's open point per host direction: `control/change` is also recorded in bizzyboat.yaml next to `control/state` (owner may veto).

### Open questions
- [ ] No open questions — plan is review-plan-ready. Owner may veto recording `control/change` in the bag.
