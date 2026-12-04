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

## Plan Review
**Status**: complete
**When**: 2026-12-04 09:29 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: ready

**Issue**: #496 — bizzyboat: record the sidescan's marine_control topics (control/state, control/change) after garmin_sidescan dropped state/change_state
**Plan**: `.agent/work-plans/issue-496/plan.md` at `8c8c2e4`
**Branch**: `feature/issue-496`
**Repository**: rolker/unh_echoboats_project11

### Evaluation

| Dimension | Verdict | Notes |
|---|---|---|
| Scope | Good | Two files, config and script only. A fresh sweep (yaml, py, sh, md outside `docs/logs`) finds no other live reference to `garmin_sidescan/state` or `change_state`. |
| Issue alignment | Good | Covers both files, both topic renames, and both stale comments. Closes the Issue Review's open point by recording `control/change` in the sonar bag, per the host's direction (owner may veto). |
| File targeting | Good | `bizzyboat.yaml` (sonar_logger list, L952; comment L936-937) and `record_sidescan_debug.sh` (L35-37, L40, L49). The udp_bridge sender (L256-260, L344-352) carries no control topics, and the plan leaves it out of scope as the issue does. |
| Consequences | Good (implicit) | The only consequences are the two comments, and the plan includes both. The plan has no Consequences, Files to Change or Prior Art section (see finding 1). |
| Principle alignment | Needs work (minor) | The plan has no `## Serves` line and no design-picture statement. Test what breaks: the change is config only and no test pins topic names; the plan should say so (finding 2). |
| ADR compliance | Good | No ADR is triggered by a recorder topic-list edit. |
| ROS conventions | Good | Topic names checked against source. marine_tools origin/jazzy f55df61 `garmin_sidescan/node.py` L491 calls `ControlServer(self)` with default options. marine_control_py (jazzy 9e40585) `control_server.py` L70-71 defaults to `~/control/state` and `~/control/change`; state is RELIABLE+VOLATILE with a 1.0 s heartbeat (L74, L113-117). Under node `/bizzy/sensors/sidescan/garmin_sidescan` this gives `.../garmin_sidescan/control/state` and `.../control/change`, which match the plan. `~/status` and `~/transmitting` are still latched and still published (L481-482). |

### Findings

1. **[Principle alignment / Serves]** The plan has no `## Serves` line. The project is not registered in `projects.local`, so no goals or design document can be looked up and "none" is acceptable. The plan also omits the template's Design Picture, Prior Art and Consequences sections. Suggested resolution: add one line each, e.g. Serves: BizzyBoat bags keep the sidescan's commanded state and commands for post-processing; design: none; prior art: marine_tools#105 and the `verify_range_scale.py` consumer; consequences: the two comments.
2. **[Verification]** `test_logging_launch.py` checks only that each recorder loads `config/bizzyboat.yaml` (L252-255); it never reads topic names. It is a regression run, not a check of this change. The plan should say so and give concrete commands:
   - `python3 -m pytest bizzyboat_project11/test/test_logging_launch.py` (or `colcon test --packages-select bizzyboat_project11 --parallel-workers 4`)
   - `grep -nE 'garmin_sidescan/state|\$\{NODE\}/state|change_state' bizzyboat_project11/config/bizzyboat.yaml bizzyboat_project11/scripts/record_sidescan_debug.sh` must print nothing.
   - `pre-commit run --files <the two files>`, which runs yamllint and check-yaml.

   The evidence that the names are correct is the source check against f55df61 recorded above, and the plan could cite it. A live `ros2 topic list` needs the driver running and is optional.
3. **[Comment accuracy]** (minor) `control/state` is VOLATILE with a 1 Hz heartbeat, not latched. The new yaml comment should say that it is republished at 1 Hz and so lands in every 300 s split, as the `sonar_info` comment above it does. It should keep "latched" for `status` only.
4. **[Note, no action]** Boat-side `control/change` will see only commands issued on the boat while topside commands are not bridged (the out-of-scope udp_bridge gap). Recording it costs nothing and keeps command history once the bridge exists, so the host's direction is sound.

### Summary

The topic names are correct against marine_tools jazzy f55df61 and marine_control_py ControlServer, and the scope matches the issue. The plan is ready for implementation. The fixes are small: add the missing Serves/design/consequences lines, state plainly that the logging test does not cover topic names and give the exact grep and pytest commands, and avoid calling `control/state` latched in the new comment.

### Recommended Actions

- [ ] Add `## Serves` (goals/design: none, project not registered) plus one-line Design Picture, Prior Art and Consequences to the plan, or put them in the implementation commit body.
- [ ] Make the verification concrete: the exact grep that must print nothing, the pytest/colcon command (with an explicit worker count), and pre-commit on the two files. Note that the logging test does not check topic names.
- [ ] The yaml comment describes `control/state` as a 1 Hz heartbeat topic, not latched.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:29 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (plan review ready, no must-fix; its small fixes go to the implement handoff)
**After**: plan
**Decision**: proceed

Directions for implement from the Plan Review at 2d113da: verify with exact commands — `grep -nE 'garmin_sidescan/state|\$\{NODE\}/state|change_state' bizzyboat_project11/config/bizzyboat.yaml bizzyboat_project11/scripts/record_sidescan_debug.sh` prints nothing; `bash -n` on the script; the yaml parses; `python3 -m pytest bizzyboat_project11/test/test_logging_launch.py` (a regression run only: it does not read topic names); `pre-commit run --files` both files. The new yaml comment does not call control/state latched (RELIABLE/VOLATILE, republished at 1 Hz, so in every 300 s split); "latched" stays for status. The commit body carries one line each for Serves, Design picture and Consequences (none / no change / new bags carry control state and commands; the udp_bridge gap is unchanged).

## Implementation
**Status**: complete
**When**: 2026-12-04 09:30 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Branch**: feature/issue-496 at `f5a6958`

Configuration only, commit f5a6958.

- `bizzyboat_project11/config/bizzyboat.yaml` (sonar_logger list): `.../garmin_sidescan/state` replaced by `.../garmin_sidescan/control/state`, and `.../garmin_sidescan/control/change` added after it. The comment now names the latched `status` and the marine_control topics (marine_tools#105); it describes control/state as RELIABLE/VOLATILE, republished on change and at 1 Hz (in every 300 s split), not latched.
- `bizzyboat_project11/scripts/record_sidescan_debug.sh`: `${NODE}/change_state` and `${NODE}/state` replaced by `${NODE}/control/change` and `${NODE}/control/state`; the comment names control/change as the command input.
- Commit body carries one line each for Serves, Design picture and Consequences, per the checkpoint.

### Verification
- grep `'garmin_sidescan/state|\$\{NODE\}/state|change_state'` on both files: no output (rc=1).
- `bash -n bizzyboat_project11/scripts/record_sidescan_debug.sh`: rc=0.
- yaml.safe_load of bizzyboat.yaml: rc=0.
- `python3 -m pytest -q bizzyboat_project11/test/test_logging_launch.py` (with /opt/ros/jazzy sourced; regression run only, it does not read topic names): 27 passed in 0.47s.
- `pre-commit run --files` both files (agent_workspace venv pre-commit; not on PATH): all hooks Passed (check yaml, yamllint, whitespace, EOF, shebangs), xml and cmake-lint skipped (no files).

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 09:33 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: approved

**Branch**: feature/issue-496 at `578f4f3`
**Base**: origin/jazzy
**Depth**: Standard (reason: whole-branch diff is 4 files, +188/-7 incl. plan and progress; the change itself is config only, 2 files, ~17 lines)
**Must-fix**: 0 | **Suggestions**: 3
**Round**: 1 | **Ship**: recommended — no must-fix findings; remaining suggestions can be applied or tracked

Checked: topic names against marine_tools origin/jazzy garmin_sidescan (`ControlServer(self)`, defaults `~/control/state` and `~/control/change`) and marine_control_py QoS (RELIABLE/VOLATILE, 1 s heartbeat); no other live reference to the retired topics in the repo; yamllint and shellcheck clean on the changed lines; `bash -n` passes; implementation matches the plan. Cross-model: gemini completed (3 suggestions, 2 of them "verify outside the diff" items already verified, dropped), codex completed (1 must-fix downgraded to suggestion, 2 suggestions). Claude adversarial: no findings.

### Findings
- [x] (suggestion) rosbag2 jazzy skips a listed topic while it has no publisher, so the first command from a short-lived publisher (e.g. `ros2 topic pub --once`) on `control/change` can be lost before the recorder subscribes; same as before for `change_state` in the debug script. Owner's call whether to set `include_unpublished_topics` / `--include-unpublished-topics`; `control/state` still records the result (codex) — `bizzyboat_project11/config/bizzyboat.yaml:957`, `bizzyboat_project11/scripts/record_sidescan_debug.sh:86` (deferred: predates this change (change_state had the same gap); rosbag2 cannot subscribe to an unpublished topic without its type, so the fix is a design question (host checkpoint 56f99b8))
- [x] (suggestion) Replaying a bag that contains `control/change` on a live graph re-issues range and transmit commands to the sonar; worth a word in the comment or excluding the topic on playback (codex) — `bizzyboat_project11/config/bizzyboat.yaml:957`
- [x] (suggestion) The script comment calls `control/state` "the device's response"; it echoes the driver's bound parameters, which is not hardware confirmation (codex, gemini) — `bizzyboat_project11/scripts/record_sidescan_debug.sh:35-37`

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:33 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (approved review, but S2 shows the host's own earlier decision added a replay hazard; reversing it and fixing S3 is cheap, so address before publish)
**After**: publish
**Decision**: address

The host reverses its decision (plan checkpoint at 80e6893, listed for the owner's veto) to record `control/change` in the main sonar bag: S2 shows that replaying such a bag on a live graph re-sends the recorded range/transmit commands to the sonar, and `control/state` already records every result. Fix pass: remove `.../garmin_sidescan/control/change` from bizzyboat.yaml (keep `control/state`) and fix its comment; in record_sidescan_debug.sh keep `control/change` (debug captures want the command history, as change_state was before) and add a comment that replaying the capture on a live graph re-commands the sonar, so play it without the driver running or with that topic excluded (`--topics`/`--exclude`); S3: the script comment says control/state echoes the driver's own parameter values, not a confirmation that the device applied them. S1 (a recorder can miss the first command on a topic with no publisher yet) predates this change and is deferred: rosbag2 cannot subscribe to an unpublished topic without its type, so the fix is a design question.

## Implementation
**Status**: complete
**When**: 2026-12-04 09:35 -05:00
**By**: Claude Code Agent (claude-opus-5-5)

**Branch**: feature/issue-496 at `7733465`
**Addressed**: Local Review (Pre-Push) at `578f4f3` (2026-12-04 09:33 -05:00)
**Commits**: 6f1162a, 0b8a37f, 7733465

Configuration and comments only. Verified first that a replayed control/change reaches the driver: marine_control_py ControlServer subscribes `~/control/change` (RELIABLE/VOLATILE) and applies each message via `set_parameters`; garmin_sidescan binds `transmit` and `range_m` through it (node.py:491-493). Jazzy's play flag is `--exclude-topics` (checked with `ros2 bag play -h`).

### Actions
- [x] S2 replay hazard: `control/change` removed from the sonar bag list (control/state kept), comment says why; the debug script keeps `control/change` and gains a replay warning with the `ros2 bag play --exclude-topics` form — `bizzyboat_project11/config/bizzyboat.yaml:935-957`, `bizzyboat_project11/scripts/record_sidescan_debug.sh:38-44` (6f1162a)
- [x] S3 wording: control/state echoes the driver's own parameter values, not a confirmation that the sonar applied them — `bizzyboat_project11/scripts/record_sidescan_debug.sh:35-39` (0b8a37f)
- [x] S1 recorder can miss the first command on a topic with no publisher yet — `bizzyboat_project11/scripts/record_sidescan_debug.sh` (deferred: predates this change; rosbag2 cannot subscribe to an unpublished topic without its type, so the fix is a design question) (7733465)

### Verification
- yaml.safe_load of bizzyboat.yaml: rc=0; no list entry for control/change remains (comment only).
- `bash -n bizzyboat_project11/scripts/record_sidescan_debug.sh`: rc=0.
- `python3 -m pytest -q bizzyboat_project11/test/test_logging_launch.py` (/opt/ros/jazzy sourced): 27 passed in 0.40s.
- `pre-commit run --files` both files (agent_workspace venv): all hooks Passed; xml and cmake-lint skipped (no files).

## Local Review (Pre-Push)
**Status**: complete
**When**: 2026-12-04 09:38 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Verdict**: approved

**Branch**: feature/issue-496 at `18051e2`
**Base**: origin/jazzy
**Depth**: Standard (reason: whole-branch tier unchanged from round 1; round 2 is a narrow check of the fix commits 6f1162a, 0b8a37f, 7733465 per handoff, no cross-model reviewers since Gemini and Codex read the whole change in round 1)
**Must-fix**: 0 | **Suggestions**: 0
**Round**: 2 | **Ship**: recommended — no must-fix findings

Checked: the new comments against marine_control_py ControlServer (core marine_control jazzy 9e40585: `_on_change` calls `set_parameters` on the bound parameter, then `publish_state`; state is RELIABLE/VOLATILE depth 1 with a 1 s heartbeat) and garmin_sidescan (marine_tools jazzy f55df61: `range_m` and `transmit` bound; `_on_param_set` sends the range/transmit command to the GCV, so a replayed control/change does re-command the sonar; `transmit` mirrors the driver's tracked `_transmitting`, not the device status flag, so "does not confirm that the sonar applied them" is accurate). `ros2 bag play --exclude-topics` exists in jazzy ros2bag (verb/play.py:80, nargs='+', bag path before it as written). control/change removed from the main bag list only; still in the debug script. S1 deferral recorded with its reason. `bash -n` passes; yamllint clean on the changed lines; shellcheck not installed here (round 1 ran it on the same script).

### Findings
- [ ] No issues found. LGTM.

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:38 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: host (round 2 approved, no findings; branch up to date with origin/jazzy)
**After**: publish
**Decision**: publish

Project pass: no host full pre-commit pass (every hook ran on each commit). S1 (first command on control/change can be missed before the recorder subscribes) stays deferred.

## Integrated Review
**Status**: complete
**When**: 2026-12-04 09:40 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Reviews-read**: none

**PR**: #497 at `ac4ef58`
**Sources**: 2 (Local Review (Pre-Push) @ `18051e2` (recorded in 5bdfc8d; covers ac4ef58 via bookkeeping), CI rollup)
**Cross-source confirmations**: 0
**CI**: pending

### Findings
No open findings. The round-2 pre-push review approved with no findings. Round 1's S1 (the recorder can miss the first command on a topic with no publisher yet) stays deferred as recorded in the Implementation entry (7733465): it predates this change and its fix is a design question. No PR reviews or conversation comments; no Copilot review was requested. CI build-and-test was still running at triage.

### False positives

## Checkpoint
**Status**: complete
**When**: 2026-12-04 09:48 -05:00
**By**: Claude Code Agent (claude-opus-5-5)
**Decided-by**: owner
**After**: merge
**Decision**: merge

Owner's answer: "1 but not squash" — merge commit (merge_pr.sh's --merge strategy). CI build-and-test passed; head e7848ea plus this entry.
