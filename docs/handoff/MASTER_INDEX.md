# Master Index

> **Historical evidence — frozen at Project-Template 2.2 migration.** For current
> workflow use [AGENTS](../../AGENTS.md) and [DEVELOPMENT](../../DEVELOPMENT.md);
> recorded external state is summarized in [STATUS](../STATUS.md). The original
> text below is retained for scoped evidence, not routine reading or authorization.
> Older current/next/active labels refer to their historical context.

Current physical firmware is Patch120C: source commit `0f346d7666ebbc415c7d72ead57d9c2dc762ee35`, source tree `5e99308e40c035d7d24b3fd2084fc182e35323f2`, app BIN SHA-256 `95ab59747d0f3a44ae8b8f153f10b13ffb9ad0e9a426c1897e141cf03e7f188a`, 1,817,872 bytes, independently verified at app offset `0x10000`. The retained sanitized installation report records the write command exit status as UNKNOWN, independent full-image verify-flash PASS and automatic watchdog-reset PASS; it did not observe app startup. Subsequent operator observations report a provisioning/runtime partial failure: portal requests failed and the startup logo/Homey status later overlapped the stale QR. Wi-Fi provisioning success is NOT VERIFIED; Homey runtime and physical awning guard are UNKNOWN. See `HANDOFF.md` and `CURRENT_STATE.md` for evidence and limits.

Patch120A remains `MERGED_SOURCE_OFFLINE_ACCEPTED`; physical RGB validation is NOT RUN. Patch120B remains `MERGED_SOURCE_OFFLINE_ACCEPTED` and `PATCH120B_PRODUCTION_READY=NO`; its OTA migration was never physically installed.

Patch120D4B is a `FROZEN_OFFLINE_CANDIDATE`, NOT_INSTALLED, with physical validation NOT RUN: source commit `23f9a0c414098c9f74669ed0dafeb56dbbef61ee`, tree `23f5dbf316b3a92aa054ebf6227da8871b5671d4`, app BIN SHA-256 `e2a6def023be8e830b7f1f5528da9302425e51c5f9a11594b3500217d1b94c38`, 1,824,960 bytes, intended app range `0x10000 / 0x600000`. `HTTP_STOP_HARD_TIMEOUT=UNRESOLVED`; runtime stack high-water is UNMEASURED; IRAM is fully allocated. Its physical installation remains a separate authorization gate.

## Historical physical state — P4N16 installed; superseded by Patch120C on 2026-11-14

Historical P4N16 physical installation: P4N16 was installed and independently app-image verified at `0x10000` (BIN SHA-256 `fd97be532dd3d770c47b640edb67402209d7c7b26650454a6ec0f5b4170ad3ac`, 1,817,040 bytes). Runtime behavior remains untested; physical guard is UNKNOWN and intermittent Homey transport reliability remains unresolved. Patch119 is complete for its approved scope. Patch120A is `MERGED_SOURCE_OFFLINE_ACCEPTED` in PR #116; source commit `f10c32b6f282002eb44d6615367e09c5750f2aa1`, tree `7d87e2d29c70572da6b70df4f7e1d1bff86fc556`, merge commit `e190273bf980d6e2a05aef4c6497f1480b416ca3`. Its offline tests/build passed; physical RGB validation was NOT RUN and flicker elimination is not established. Patch120B is `MERGED_SOURCE_OFFLINE_ACCEPTED` in PR #117; source commit `c101150ed82330583c5606d27ab36d4a58b63eee`, tree `f6542342c2e3ced21a7e589e80a2e87e68cb31e4`, merge commit `55f8d77eca8d9b48652ff7af1b9978cefef09c84`. `PATCH120B_PRODUCTION_READY=NO`: production signing and native key compatibility passed offline, and GitHub Pages is active with harmless smoke content only; production firmware/manifest delivery, USB migration, physical OTA and rollback remain unverified or not run. Factory 1.0.0/sequence 1000000 and OTA 1.0.1/sequence 1000001 artifacts were hash-verified in restricted owner-only release outputs. The distinct factory/OTA bootloader hashes are explained by differing embedded build timestamps and corresponding integrity trailers; use only the factory bootloader for migration. The candidate's disposable-test-signed build and tests are offline evidence only; the native flash API has no hard software recovery bound if it never returns, and supervisor runtime stack high-water is unmeasured. At the time of the Patch120B publication record, P4N16 was reported installed; Patch120B runtime and physical awning guard remain unverified/UNKNOWN. Documentation closure PR #115 merged at `98e75e85de1c3f34109e6d5cbb4b2b16c813c501`. PR #117's merge tree is `f6542342c2e3ced21a7e589e80a2e87e68cb31e4`; the subsequent publication-status documentation commit `b3e7397dbad25c3b3afabca5da8961dbcd26469f` has tree `96522c8077c5eb255bcc75d3bb33e4bd9a52317f`. See `HANDOFF.md` and `CURRENT_STATE.md` for full installation and source records.
## Historical P4N13 record (superseded by P4N16):
P4N13 was independently app-image verified at `0x10000` (BIN SHA-256 `595d84d1f90b8ece452da318dabbf203998e59b83a59c25866a46e0926bce413`; ELF SHA-256 originally reported as `87bdd391a07e4260e014c50179496b838490b205910432b937a226441b32e2ae`, original ELF unavailable and hash not independently reverified). Operator-read installed metadata was app version `dbe2d4f-dirty`, build date `Nov 10 2026`, time `23:00:44`, consistent with source base `dbe2d4fc035b428972af8e67c27cada914104722`; corroborative only, not a substitute for BIN or ELF identity. The single app-only write, independent verification and planned watchdog-reset passed. Runtime `3561075408` reached READY on boot-auto sequence 1 at 20,622 ms; Favorites was HTTP 200 in 1,113 ms. A fresh generation-1 snapshot with 19 zones/79 devices was observed; the Devices diagnostic reported a complete HTTP 200 body with Content-Length 314,102, but did not expose exact received body bytes. The operator confirmed the requested startup logo behavior across observed phases; no video or natural Homey-error screen was captured. Three early diagnostic GETs timed out during startup and five later responses were complete valid JSON. An additional operator-supplied same-runtime observation reports successful inventory sequence 542 at 36,790,533 ms, including complete validated Devices response (314,137/314,137 bytes), fresh awning snapshot and all three aliases matched. This supports the reported runtime period only; historical intermittent transport defects are not considered repaired. Evidence: `PATCH119P4N13A_PHYSICAL_EVIDENCE_20261111.zip` (SHA-256 `e3fda30453f087676058d8050797053a7b75a62ce83f42851fe36e889dd5c136`). Physical guard remains UNKNOWN; no Homey mutation, commissioning or awning movement occurred. The validated source lineage is committed locally as `182f9760f39ec938214c3b87273b5d8327c046be` on `patch-119p4n13-startup-logo-persistence` (base `dbe2d4fc035b428972af8e67c27cada914104722`); PR #113 is merged to `main` at `1184dac70f4fe7d112f92460ea8266b094c692a2`.

## Canonical workspace migration – 2026-10-28

The canonical local checkout is `/Users/petter/GitHub/ESP32-Homey-Wall-Panel` on `main`; determine the active checkout from Git rather than assuming this machine-specific path. The archived reserve is `/Users/petter/Archives/ESP32-Homey-Wall-Panel/GitHub_Archive_20261028/Reserve-Worktree/ESP32-Homey-Wall-Panel-Current` on `workspace-main-20261027`. The original four local file versions and untracked `SCRATCHPAD.md` were preserved in the private migration backup at `/Users/petter/Library/Reports/ESP32_HOMEY_CANONICAL_MIGRATION_20261028/20261028T213756_original_main_dirty_backup/`. The original checkout was fast-forwarded to the then-verified main `9c6f6ccccae125707a22d9a5ca755a2be6693298` before the two local documentation commits. See `HANDOFF.md` for the migration details; verify live refs before acting.


Historical P4N12 installation and first-boot observation — superseded by P4N13: P4N12 was independently app-image verified at `0x10000` (BIN SHA-256 `2d03db4aedc8d7f25827c3471bfa0965f959c6c1fc6fe05400a0b34358f9c8d9`; ELF SHA-256 `df314e95a058e2c4072fd740542a1e3c27a18f3261b9a9a30ea10479e033acf6`). The one app-only write, independent verification and planned watchdog-reset passed. Runtime `2358527512` reached READY on boot-auto sequence 1 at 21,318 ms; the complete Devices response was HTTP 200 with Content-Length 314,132, snapshot generation 1 fresh, 19 zones and 79 devices. `first_failed_inventory` remained null; no failed inventory occurred to correlate. The sanitized observer did not retain exact Devices body_bytes. Classification `FIRST_BOOT_SUCCESS`; this does not establish socket release or long-term transport reliability. Available evidence: `PATCH119P4N12A_PHYSICAL_EVIDENCE_20261110.zip` (SHA-256 `81512c633d9520cd875fe67beaeefe1ab841990a41be66ff5cfb03f69c4087ad`, 27,800 bytes), independently verified with ZIP integrity PASS and all 35 internal SHA-256 entries PASS. It contains the P4N12A task identity, physical flash and image verification results, diagnostic observations, and handoff reconciliation; it supports the recorded physical installation and `FIRST_BOOT_SUCCESS`. A historical handoff referenced SHA-256 `ed03dd16e6c0032a12e6b7587292214b46b60a47f2e6317671aa1918eb4f902f`; that archive is unavailable and the relationship between the two hashes cannot be determined. No conclusion is made whether the historical hash identifies an earlier artifact or reflects a documentation error. Physical guard remains UNKNOWN; no Homey mutation, commissioning or awning movement occurred.

Historical P4N3/P4N7 observations (superseded by P4N9A and later P4N12): Operator supplied two same-image observations: P4N3 post-flash watchdog boot had a first Favorites connect failure; after USB power removal/reconnection, sequence 1 completed, a generation-1 snapshot was published and READY was reported at about 17,785 ms, followed by a successful generation-2 inventory. These are supplied observations, not locally recaptured paired traces. Reset-path causality is not established. A prior P4M2 watchdog boot succeeded; it counters a universal watchdog failure but is not a P4N3 control.

PATCH119P4N7 Case A is complete: the identical P4N3 app was written once at 0x10000, independently verified, and started by the planned watchdog reset. Boot-auto attempt 1 reached READY at 22,409 ms with a complete inventory and fresh generation-1 snapshot (19 zones, 79 devices). The prior Case A Favorites failure was not reproduced. P4N7 Case B was performed after separate authorization and USB-only confirmation, but boot-auto sequence 1 failed at Devices (`ESP_ERR_HTTP_EAGAIN`, HTTP 0, fresh connection, no complete headers/body); no snapshot or READY was observed within 90 seconds, and sequence 2 was in progress at capture end. The current pair (A pass/B failure) is mixed against the historical operator-supplied A failure/B success; reset-path causality remains unestablished. No source, timeout or recovery change is planned; physical guard remains UNKNOWN and no Homey mutation, commissioning or awning movement is authorized. See current entries in `HANDOFF.md` and `CURRENT_STATE.md`; earlier P4M2 sections below are historical.

Historical handoff before the P4N9A installation: `docs/handoff/HANDOFF.md` and
`docs/handoff/CURRENT_STATE.md` in the P4N3 worktree at
`Patch119P4N3 worktree`. At that prior checkpoint, Patch119P4M2 was
physically installed and independently image-verified at `0x10000`; its
planned watchdog boot reached Homey READY in the same runtime after an early
`connecting_homey` observation. Boot-auto inventory attempt 1 completed with a
complete Devices body and fresh generation-1 snapshot (19 zones, 79 devices).
Operator confirmed the dashboard, RGB diagnostics/refresh behavior,
Systemdiagnostik scrolling and both awning bar alignments pass. P4M2 passed offline regressions and ESP-IDF build; the
underlying Homey timeout cause and long-term reliability remain unproven.
Physical durable guard state is UNKNOWN. No commissioning, awning movement,
Homey mutation or rollback occurred. Offline evidence is in
`PATCH119P4M2_FINAL_EVIDENCE_20261108.zip`; physical logs and
sanitized diagnostics are in
`PATCH119P4M2_PHYSICAL_RUN_20261108`.
The 690-second passive reliability capture observed repeated inventory
transport failures (including two EAGAIN results), followed by recovery without
reboot and successful sequences through 28. The capture could not establish
fresh-versus-reused TCP connections for the new failures; event-page responses
were unusable. See
`PATCH119P4M2_POSTFLASH_PASSIVE_CAPTURE_20261108.zip`. Long-term
reliability and the physical guard state remain unverified/UNKNOWN.

P4M3A's exact-source audit found that a failed TLS connection can leave
`ssl_initialized=true` with a NULL TLS pointer; the later `base_close()` then
returns `-1`. The first socket-close result may have been ignored, so this
explains the latched error but cannot prove socket release or physical
sequence-18 causation. No production fix is safe at the application boundary.
See the P4M3A section in `docs/handoff/HANDOFF.md` before continuing.

P4M3 is an offline-only partial causal audit in the isolated
`patch-119p4m3-latched-close-error` worktree. A production-linked host test
reproduces a stale close-error abort before Favorites, but ESP-IDF/lwIP
inspection does not establish safe socket release after a close failure, so no
production fix or firmware build was made. Focused and 12 established
regression runners pass; physical causation remains unproven and the durable
awning guard remains UNKNOWN. See the current P4M3 section in
`docs/handoff/HANDOFF.md` before continuing.


1. `AGENTS.md`
2. `PROJECT_INSTRUCTIONS.md`
3. `docs/handoff/CURRENT_STATE.md`
4. `docs/handoff/AI_MEMORY.md`
5. `docs/handoff/HANDOFF.md`
6. `SCRATCHPAD.md`
7. `docs/architecture/DESIGN_DECISIONS.md`
8. `docs/architecture/DISPLAY_UX_AND_CONTROL_ARCHITECTURE.md`
9. `docs/architecture/HOMEY_INVENTORY_CONTRACT.md`
10. `docs/architecture/ATHOM_CLOUD_NATIVE_ARCHITECTURE.md`
11. `docs/architecture/ATHOM_OAUTH_AND_HOMEY_SELECTION_UX.md`
12. `docs/development/DEVELOPMENT_WORKFLOW.md`
13. `docs/development/VALIDATION_WORKFLOW.md`
14. `docs/hardware/HARDWARE_BASELINE.md`
15. `docs/history/PATCH_HISTORY.md`
16. `docs/history/PATCH_010B_PHONE_PROVISIONING_RUNTIME_FOUNDATION.md`
17. `docs/history/PATCH_011_LIVE_ATHOM_OAUTH_HOMEY_CONNECTION.md`
18. `docs/history/PATCH_011X_POST_MERGE_BASELINE_AND_ATHOM_ARCHITECTURE_RECONCILIATION.md`
19. `docs/history/PATCH_012_MULTI_PAGE_DASHBOARD_AND_CONFIGURATION_UI_FOUNDATION.md`
20. `docs/history/PATCH_013_READ_ONLY_HOMEY_DEVICE_SNAPSHOT_FOUNDATION.md`
21. `docs/history/PATCH_014_READ_ONLY_HOMEY_SNAPSHOT_TO_DASHBOARD_BINDING_FOUNDATION.md`
22. `docs/history/PATCH_015_PRIVATE_HOMEY_ALIAS_PROVISIONING_FOUNDATION.md`
23. `docs/history/PATCH_016_LIVE_READ_ONLY_FAVORITE_LIGHT_STATUS.md`
24. `docs/history/PATCH_017_VERIFIED_HOMEY_FAVORITES_BINDING.md`
25. `docs/history/PATCH_018A_PANEL_UI_SWIPE_DIAGNOSTIC_RESOLUTION.md`
26. `docs/history/PATCH_018B_POST_MERGE_STATE_RECONCILIATION.md`
27. `docs/history/PATCH_019A17_CLOUD_TO_HOMEY_TLS_LIFECYCLE_HANDOFF.md`
28. `docs/history/PATCH_021_HOMEY_REMOTE_PANEL_UI_RESPONSIVENESS_DIAGNOSTICS.md`
29. `docs/history/PATCH_022_PANEL_UI_SCROLL_RESPONSIVENESS.md`
30. `docs/history/PATCH_022A_POST_MERGE_RUNTIME_EVIDENCE_RECONCILIATION.md`
31. `docs/history/PATCH_023_PANEL_UI_RENDER_PATH_REQUIREMENTS.md`
32. `docs/history/PATCH_024_PANEL_UI_RENDER_PATH_ATTRIBUTION_DIAGNOSTICS.md`
33. `docs/history/PATCH_025_BOUNDED_HOMEY_INVENTORY_SCHEMA_DIAGNOSTICS.md`
34. `docs/history/PATCH_025A_POST_MERGE_RUNTIME_EVIDENCE_RECONCILIATION.md`
35. `docs/history/PATCH_026_PACKAGE_3B_REQUIREMENTS_AND_SCOPE_LOCK.md`
36. `docs/history/PATCH_027_FIRST_PACKAGE_3B_COMMAND_SLICE_SCOPE.md`
37. `docs/history/PATCH_027A_POST_MERGE_STATE_RECONCILIATION.md`
38. `docs/history/PATCH_028_HOMEY_STARTUP_STATUS_READINESS_OPTIMIZATION.md`
39. `docs/history/PATCH_028A_PRE_READY_HOMEY_STATUS_SHELL.md`
40. `docs/history/PATCH_029_HOMEY_FAVORITES_STATUS_BINDING.md`
41. `docs/history/PATCH_029A_POST_MERGE_RUNTIME_EVIDENCE_RECONCILIATION.md`
42. `docs/history/PATCH_030_PANEL_UI_RENDER_PATH_STABILIZATION.md`
43. `docs/history/PATCH_031_HOMEY_PRE_SELECTION_AUTH_RESTORE.md`
44. `docs/history/PATCH_032_TRANSPORT_POLICY_CLOUD_TIMEOUT_TEST_BASELINE_REPAIR.md`
45. `docs/history/PATCH_037_VERIFIED_HOMEY_FAVORITE_LIGHT_TOGGLE_COMMAND_TRANSPORT_FOUNDATION.md`
46. `docs/history/PATCH_041A_POST_MERGE_RUNTIME_EVIDENCE_RECONCILIATION.md`
47. `docs/history/PATCH_042_LIVE_STRICT_LOCAL_READ_ONLY_AWNING_EVIDENCE_CAPTURE_RUNNER.md`
48. `docs/history/PATCH_042A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
49. `docs/history/PATCH_043_ATHOM_OAUTH_REMOTE_ONLY_AWNING_CANDIDATE_DISCOVERY.md`
50. `docs/history/PATCH_043A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
51. `docs/history/PATCH_044_NO_SIDE_EFFECT_ATHOM_OAUTH_SESSION_GATE.md`
52. `docs/history/PATCH_044A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
53. `docs/history/PATCH_045_OFFICIAL_HOMEY_CLI_INSTALLATION_RESOLVER.md`
54. `docs/history/PATCH_045A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
55. `docs/history/PATCH_046_DIRECT_PINNED_HOMEY_API_OAUTH_STORE_ADAPTER.md`
56. `docs/history/PATCH_046A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
57. `docs/history/PATCH_047_STORAGE_ADAPTER_INHERITANCE_CLOSURE.md`
58. `docs/history/PATCH_047A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
59. `docs/history/PATCH_048_API_VERSION_AWARE_INTERNET_ONLY_HOMEY_STRATEGY.md`
60. `docs/history/PATCH_048A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
61. `docs/history/PATCH_049_VOLATILE_HOMEY_SESSION_CACHE_IMMUTABLE_OAUTH_STORE.md`
62. `docs/history/PATCH_049A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
63. `docs/history/PATCH_050_BOUNDED_VOLATILE_ATHOM_OAUTH_REFRESH.md`
64. `docs/history/PATCH_050A_POST_MERGE_OFFLINE_VALIDATION_RECONCILIATION.md`
65. `docs/history/PATCH_051_PRIVATE_AWNING_BINDING_PROVISIONING_FOUNDATION.md`
66. `docs/history/PATCH_051A_POST_MERGE_BUILD_VALIDATION_RECONCILIATION.md`
67. `docs/history/PATCH_052_READ_ONLY_INVENTORY_REFRESH_RECOVERY_GATE_DECOUPLING.md`
68. `docs/history/PATCH_052A_POST_MERGE_DURABLE_STATE_RECONCILIATION.md`
69. `docs/handoff/PATCH117O_HOMEY_READY_REGRESSION_REFERENCE.md`

## Canonical workspace migration – 2026-10-28

The repository checkout on `main` is the canonical development worktree. Find
its location with `git rev-parse --show-toplevel`; archived reserve worktrees
are not default development sources. The canonical workspace migration and
preserved local backup are historical operator-environment details. Verify live
Git state and the current handoff before work.

## Current Durable State – Patch113 – 2026-10-25

- Before integration, live `origin/main` was verified at `d30df155e8f701ce704fe395b886dd622e38fc87`, tree `3948dbac0a4cccf456034f3bd4a4092150c92122`; verify current refs before future work.
- Patch113 source `6ae35162bb17d99f80178c3632be7f387f95ab31`, tree `6fc23c3c7358e21eda4ba0ab3b7e0337f9aca8d9`, is the installed and physically verified functional source (app version `6ae3516`). Operator reports Homey READY, 79 devices/19 zones, correct user-commanded Solskydd and Balkongmarkis movement feedback, and no observed display flicker. No unintended movement was reported. This evidence does not establish long-term stability.
- Production defaults: awning_2=1 and awning_3=1; awning_1 remains disabled. Existing identity, alias, snapshot-freshness, generation, adjacent-step, debounce, exclusive-command, uncertain-motion, confirmation and no-automatic-write-retry gates remain. No automatic command is issued at startup or during refresh.
- Homey transport failures remain intermittent at some startups; root cause and long-term reliability are unresolved. Do not infer a transport fix from successful observations.
- Patch112 is an offline-only mock-tested candidate and was not installed. Patch114/Patch115 are excluded from this integration.
- Release evidence for installed source: ESP-IDF v6.0.1 ESP32-S3 production-default build, app `6ae3516`, BIN SHA-256 `7be18cafa57f883b089ca16ecf675ad54c7776b757a63e33a7ce390008ca4a2f`, ELF SHA-256 `b00cf2c96cf7ad2c022fba8503fd29e6310cc8b6c982f1755858c7afcca1ce16`, factory partition fit PASS. Package: `local artifact package (path omitted)`. These hashes are for the installed source release; do not claim a later integration build is byte-identical.
- At the time of the Patch113 integration, the primary checkout was at `176e1a634eba060bd53427f2d12791db61fbc53e` with four local paths. This historical checkout state was superseded by the 2026-10-28 canonical workspace migration above. Historical Patch102/Patch103 status from main is retained below as superseded context.

## Historical durable-state snapshot – 2026-10-19 (superseded)


- At the start of Patch102, `origin/main` was verified as `d2755178fb829f870b747af30bda4a9002a96dfd`. Verify actual remote refs before every task; this is an evidence anchor, not a permanent main pin.
- Patch095 / PR #102 is merged; production awning write-arm defaults remain 0/0.
- Patch097 / PR #103 through Patch100 / PR #106 are reported OPEN/DRAFT/DO NOT MERGE with operator-reported physical display failures. Patch100 did not improve flicker and may have worsened it; Homey READY and periodic inventory were reported working. Its historical internal-heap minimum was 1,163 bytes, not current free memory.
- Patch099 / PR #105 remains OPEN/DRAFT. Two filmed startups after its flash showed flicker and temporary image shift/doubling; one retained the shift, one recovered. Homey and inventory observations were normal after the second start; later minimum internal heap reported 895 bytes. Root cause remains unknown.
- Patch101 / PR #107 remains OPEN / DRAFT / NOT MERGED. The operator reports continued display flicker during Homey work and after READY, with Homey READY/snapshot PASS. Its 180-second serial capture observed `sf`/restart deltas of +12 during boot-auto work (+8 within inventory), +7 and +6 during two periodic inventory windows, with increases also outside those windows. Sampled bounce-copy maximum was 1,163 us. Internal heap low-water mark was 767 bytes since boot, not current free heap; minimum instantaneous sample was 3,023 bytes. Ten diagnostic detail records were dropped. Evidence supports correlation, not causation.
- Patch102 / PR #108 is OPEN/DRAFT/NOT MERGED, source `617ae96f596c5987b70e9b0d963ed755f1da8db8` based on Patch101 source `4e047fce0f35e32ce0d511c04b74e7d45a209c9e`. Build/image validation passed for `PATCH102-RGB-PCLK12-20261019`, BIN SHA-256 `6bf65184b77b9c90a6150c676ef2c24a9ebf5941144d636ea7545239a0f290eb`; one app-only flash reported hash verification and RTS reset, with process exit code not captured. The build override requested 12 MHz; physical PCLK was not measured. A 180.176 s capture logged +6 RGB shortfalls/+6 restart paths by 9.27 s uptime. Operator reports no visible flicker but Homey READY failure. Supplied live status reports retrying; boot-auto attempt 9 failed at devices with `ESP_ERR_HTTP_EAGAIN` (28679), HTTP 0, while Favorites returned 200. `TCP_CONNECT_FAIL` is a generic fallback, not proof of a TCP connect failure. One passive `GET /homey/live-status?diagnostics=1` has since returned HTTP 200 using the STA address recorded in Patch102's panel serial log (address not recorded here). It showed current `ready` state and successful periodic inventory sequence 37 with a published snapshot and Favorites HTTP 200. `devices_http_capture` remains the earlier first-failure latch from sequence 20: `ESP_ERR_HTTP_EAGAIN` (28679), HTTP 0/no headers or bytes, one read ending with errno 11, reused underlying connection and zero connect calls. This supports a reused-connection read-side EAGAIN before headers; the underlying socket condition is unproven. `TCP_CONNECT_FAIL` is a generic fallback, not proof of TCP connection failure. The passive handler performs read-only snapshot/alias diagnostics; alias inspection uses NVS read-only. The latest successful inventory and latched device failure are different time points. Do not merge before operator assessment.
- Original checkout HEAD `176e1a634eba060bd53427f2d12791db61fbc53e` remains intentionally older with four preserved dirty paths; it is not current `origin/main` and must not be synchronized or changed.
- Production awning write-arm defaults remain 0/0. Isolated test builds use temporary 1/1 overrides for awning_2/3; awning_1 remains disabled.


- Later Patch102 operator/runtime observation, without a new firmware image: display flicker NONE_OBSERVED, Homey READY and dashboard PASS at observation; periodic inventory sequence 43 PASS, snapshot generation 9 published, 19 zones, 79 devices, all three awning aliases available, latest transport perform error 0 / HTTP 200. Historical minimum internal RAM 1,075 bytes is not current free memory. This does not establish that all intervening requests succeeded or long-term stability. Earlier EAGAIN, sequence-20 first-failure latch and retrying evidence remain historical; `TRANSPORT_ROOT_CAUSE=NOT_ESTABLISHED`, `LONG_TERM_STABILITY=PENDING`. Source review indicates failed HTTP performs already close the transport while retaining the client handle; ESP-IDF v6.0.1 returns a successfully closed handle to INIT so the next perform reconnects. No concrete remaining recovery defect is established.
- Still later operator observation after USB reconnection on Patch102: display flicker NONE_OBSERVED, but Homey READY failed; live status showed `homey_connection_error`, `homey_data_state=error`, and no published snapshot. Boot-auto attempt 5 ended at 239,159 ms in `devices` with `ESP_ERR_HTTP_INCOMPLETE_DATA` (28684), raw HTTP 200, after 15,668 ms; the final inventory failed. The 19-zone/79-device counts are historical, not a current snapshot. Alias store was valid. This is incomplete-response evidence, not proof of TCP-connect failure. Preserve prior successful sequence-43 and earlier EAGAIN/latch observations as separate time points; transport root cause and long-term stability remain unestablished.

## Historical durable-state snapshot – pre-PR #101 (superseded)

- stable branch: `main`; Patch089's verified functional merge commit is
  `e49a3f7161bd40943a6774e61f60f4e7ea3ae918`, tree
  `a0c28b585478770f983e2bde35c619b900f21294` (PR #100). At this reconciliation,
  GitHub `main` was observed at that same commit/tree. A later documentation-
  only commit may advance `main` without changing Patch089's functional source;
  verify the actual remote ref before each new task;
- PR #98 merged Patch087 at `119c5de08687f14cded02390a1207b3a9a636792`;
  PR #99 merged Patch088 at `033500d0d306af44816cc4d53567f167e7ef0f03`;
  PR #100 merged Patch089 at its functional merge commit above;
- latest user-reported installed application remains Patch087, app version
  `119c5de`. The operator reports 7/7 physical checks, but available Patch087
  implementation/release reports predate installation and record runtime as
  NOT_VERIFIED / flash NOT_RUN. Treat this as operator-reported evidence only;
  do not infer captured or instrumented runtime metrics;
- Patch088 is merged but not installed and has offline evidence only for its
  continuous-readback/five-step target behavior. Patch089 is merged but not
  installed. Its corrected theme candidate has targeted LVGL and clean
  ESP-IDF v6.0.1 evidence, but its recorded image identifies as
  `35f2081-dirty`; no post-merge release BIN for `e49a3f7` is established;
- both awning_2/3 write-arm defaults remain 0/0; awning_1 remains disabled.
  No physical awning motion or Homey write is established or authorized;
- next gate: clean post-merge Patch089 release build and image/partition
  validation in an isolated worktree, followed by a separate authorization
  gate before any physical app-only installation. NVS_BACKUP remains
  NOT_VERIFIED; app-only flash does not rule out firmware-initiated persistence;
- flicker root cause remains INCONCLUSIVE. Latest reported installed firmware
  is Patch087; Patch089 theme behavior is not physically verified. Recurrent
  flicker investigation is DEFERRED while the panel remains reported
  flicker-free. Long-term stability and target memory margin remain PENDING;
  broad host regression remains PARTIAL for two documented FAIL_PREEXISTING
  suites;
- the original local checkout remains at
  `176e1a634eba060bd53427f2d12791db61fbc53e` with four preserved dirty paths;
  always verify live refs and worktrees before later work;
- AGENTS.md permits documentation-only direct-main work only under its stated
  safeguards and with explicit current-task commit/push authorization.
  Functional, security-sensitive and firmware work retains the controlled
  process. Historical roadmap detail remains in SCRATCHPAD.md, whose older
  Patch086-era priorities are superseded by this current durable state.

## Historical Merge Records

The following merge identities are preserved as history; they do not describe
the current main commit or current next patch.

- stable branch at the earlier Patch052A reconciliation: `main`;
- repository merge at that earlier point:
  `93f7cb206b67609c5c8a5539686c53afab6d0c4d`;
- repository tree at that earlier point:
  `47ca3ccdf7a9c227df821cde6103df73b50c0376`;
- privacy durable reconciliation PR #56 actual merge:
  `24405241476901170a75321aeeb938cc4b3faf5c`;
- Patch038: `COMPLETE / MERGED`, PR #57, merge
  `58f42ddc0f2a4f2c6776d83b7ce416af0fe8afbc`;
- Patch038A: `COMPLETE / MERGED / RUNTIME_VERIFIED`, PR #59, merge
  `72c045dce5366e933309200f5f9287581d8252b6`;
- Patch039: `COMPLETE / MERGED / CLEANED UP`, PR #60, merge
  `722cedce02b2c30bcafd1aadb0985bd83224b460`;
- Patch040: `COMPLETE / MERGED / LOCAL_MAIN_SYNCED / FEATURE_BRANCH_REMOVED`,
  PR #61, merge `f42298254877a54669bbab726dabfdea58eb919d`;
- post-Patch040 durable reconciliation: PR #62, merge
  `6a33e66a6b78aab5671de939b9bdae4bd6992285`;
- Patch041: `COMPLETE / MERGED / RUNTIME_CAUSALITY_VERIFIED`, PR #63,
  source `24146fbde92d23e6ae8f535bf01d94ce22a4a29e`, merge
  `9b4560a2f812f436e0a45fae605f90d7d3b9bcda`;
- Patch041A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #64,
  source `d01e435848554b5dbfd993a4c3d574aacfbb4558`, merge
  `85ff9d0a5da95ac086ae396c6cf16ce0b02961f3`;
- Patch042: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #65,
  implementation `519b22bb02aa4759b76b6a5c7a64a0e1aaadf856`, validator follow-up
  `e656157c1b0a7792d7720bf47aa7a4b785495b40`, merge
  `b02ce842113183b10648510eda1b030b2d46853a`;
- Patch042A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #66,
  source `6108d91984184aebf85536f31d26aa3331e1c985`, merge
  `90bb7463e1e3d0963ff6c1c6c560331608e31990`;
- Patch043: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #67,
  source `2ad4dfdb65d1f796cc08d7279b10b4d574e5c190`, merge
  `6f212db823efd507b1892e718401abbcf3e8b3db`;
- Patch043A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #68,
  source `ca9cdde1ed445eb29919c04cdc606c42ab7bdcb3`, merge
  `9359dab6143cb42a2fdb0a0a4478cf996b3b2b69`;
- Patch044: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #69,
  source `0ba26d831b28521231976cb12f3b4ee7286e313d`, merge
  `8ac1c8554f0eefbd4922af110bc419b4de6e1045`;
- Patch044A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #70,
  source `7494b84f294c28a0ae723906a346a0803d2f5e35`, merge
  `26e63256748b0c33044585edde274c17e73d35b1`;
- Patch045: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #71,
  implementation `af0ebc06d93d60783b3d6498463533cfa0b81598`, test-only follow-up
  `ce9a4f835b53b4ef6b4126f8a5259910ab61e16d`, merge
  `05af7a714324f376f480b12ee0298c9ad2c00636`;
- Patch045A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #72,
  source `0fb1fb0958e4a35baa211794d822e8b987090fed`, merge
  `6be7b5a791f3b65056096406a57ff15b580a5623`;
- Patch046: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #73,
  source `6f3ec6602456220de78c55c45a265b4e6b463ca0`, merge
  `760920ee4e8484a8577c38f11a67dbca780529e9`;
- Patch046A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #74,
  source `7ca4b71b27248e9e889fd23613252b1cb64473b1`, merge
  `5f748b31ba38b93f39bf6d728c3911a06253993e`;
- Patch047: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #75,
  implementation `d419072a875109a530d7824eb276128f44e49f43`, real-module regression
  `55fec4092d22f3f19989c4d939a489eb6f4140b0`, test-callsite follow-up
  `929d3f43292591efe9f3f52633d227c81db5a77e`, merge
  `fcd06a507f7ed18cd992064e4c0e566949f0d0c1`;
- Patch038 source branch: retained at
  `e8ba2ceed871ec5de4ced8188635875f0f7434e8`;
- Patch038A source branch: retained at
  `1c1dad8913a60b9a3761fcd165aaf9f964efcdbf`;
- Patch039 remote feature branch: `ABSENT`;
- Patch040 remote feature branch: `ABSENT`;
- Patch047A: `COMPLETE / MERGED / REMOTE_VERIFIED / SELF_FINALIZING`, PR #76,
  source `478d73cbc5cffec113d758ef5c9922a98eba5245`, merge
  `f111e9f71f3744bb9aafe6dbf8e2e1b829bd458f`;
- Patch048: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #77,
  implementation `3c4300cd42747c80becfabf9bec17e3b4930ce99`, final PR head
  `1f334b13e396af80e35362eaeec40b13a676238e`, merge
  `4c35c08b421aaf9099dde80af51abc80e0b7acbb`, tree
  `a1a6b1e2675d13ee5833e0fd6cb5e36b9f84f534`, validation `114 / 114 PASS`;
- Patch049: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #79,
  implementation `10ca8d5adb8032df3185dda077f6595e53006c82`, final PR head
  `fcb9be734dcecaafa8c5c5068f00a5e10a7ac131`, merge `42ffd1d1d06e1354fbb65c46fa12be86a196cad9`, tree
  `0f74fbd0bae82c1bf2adf00e7c8b9713e664ca7a`, validation `117 / 117 PASS`;
- Patch050: `COMPLETE / MERGED / OFFLINE_VALIDATED`, PR #81,
  source `542e7381e2892169190ec6966f54d0b7115a13c7`, final PR head `35e366ca12363daa3d5e9eb4e43e5c7da4e899d5`, merge
  `d1305c81c84bf78895edb7f2548755a94eac11ec`, tree `eaaac97104267c81f4de4e1a9e993007c6e1389c`, validation `124 / 124 PASS`;
- Patch051: `COMPLETE / MERGED / BUILD_VALIDATED`, PR #83,
  source `b3b8e6f5b3cbb060ae3735819edadf9aa753c3a6`, final PR head `3b590d96a7f8bdd5986cc3a2ab4aabb7efa879c0`, merge
  `38e2cef7849085670fbf21c1bae3ca489cd84b5a`, tree `0e2836e1e2266e0d45789fd2e7df198dfff52287`, merged tree equals validated tree `PASS`;
- Patch052: `COMPLETE / MERGED / BUILD_VALIDATED`, PR #85, source `34ce797bf66e9ca999a48090ecc582e7da1dcc19`, merge
  `93f7cb206b67609c5c8a5539686c53afab6d0c4d`, tree `47ca3ccdf7a9c227df821cde6103df73b50c0376`, canonical build `PASS`, matched-baseline build `PASS`, runtime validation `NOT_RUN`;
- Patch052A: `DOCUMENTATION_ONLY / POST_MERGE_DURABLE_STATE / SELF_FINALIZING`, base `93f7cb206b67609c5c8a5539686c53afab6d0c4d`, no firmware/source/test/runtime change;
- active functional development patch at the earlier Patch052A reconciliation: `NONE`;
- active functional development branch at the earlier Patch052A reconciliation: `NONE`;
- next functional patch at the earlier Patch052A reconciliation: `UNDECIDED`.

## Reconciled Merge Chain Through Patch041

The verified current-state merge chain after the privacy maintenance repair is:

- privacy maintenance repair PR #55:
  `db0b8bd6f484decbdaa4c8163f84ee335b7c1248`;
- privacy durable-state reconciliation PR #56:
  `24405241476901170a75321aeeb938cc4b3faf5c`;
- Patch038 PR #57:
  `58f42ddc0f2a4f2c6776d83b7ce416af0fe8afbc`;
- Patch038A PR #59:
  `72c045dce5366e933309200f5f9287581d8252b6`;
- Patch039 PR #60:
  `722cedce02b2c30bcafd1aadb0985bd83224b460`;
- Patch040 PR #61:
  `f42298254877a54669bbab726dabfdea58eb919d`;
- post-Patch040 durable reconciliation PR #62:
  `6a33e66a6b78aab5671de939b9bdae4bd6992285`;
- Patch041 PR #63:
  `9b4560a2f812f436e0a45fae605f90d7d3b9bcda`;
- Patch041A PR #64:
  `85ff9d0a5da95ac086ae396c6cf16ce0b02961f3`;
- Patch042 PR #65:
  `b02ce842113183b10648510eda1b030b2d46853a`;
- Patch042A PR #66:
  `90bb7463e1e3d0963ff6c1c6c560331608e31990`;
- Patch043 PR #67:
  `6f212db823efd507b1892e718401abbcf3e8b3db`;
- Patch043A PR #68:
  `9359dab6143cb42a2fdb0a0a4478cf996b3b2b69`;
- Patch044 PR #69:
  `8ac1c8554f0eefbd4922af110bc419b4de6e1045`;
- Patch044A PR #70:
  `26e63256748b0c33044585edde274c17e73d35b1`;
- Patch045 PR #71:
  `05af7a714324f376f480b12ee0298c9ad2c00636`;
- Patch045A PR #72:
  `6be7b5a791f3b65056096406a57ff15b580a5623`;
- Patch046 PR #73:
  `760920ee4e8484a8577c38f11a67dbca780529e9`;
- Patch046A PR #74:
  `5f748b31ba38b93f39bf6d728c3911a06253993e`;
- Patch047 PR #75:
  `fcd06a507f7ed18cd992064e4c0e566949f0d0c1`.

Historical statements earlier in `docs/history/PATCH_HISTORY.md` remain
historical evidence and are not rewritten. This Durable State section is the
current repository authority together with `docs/handoff/CURRENT_STATE.md`.

## Patch038 / Patch038A Evidence Boundary

Patch038's own validation/publication had no flash, firmware runtime or Homey
mutation. Patch038A later verified the bounded Favorite-light write path for
widgets 4 and 5, including HTTP 200, authoritative refresh and final
panel/Homey/physical-state agreement without automatic write retry.

```text
Patch038 offline validation
!=
Patch038A later runtime evidence
```

## Patch039 / Patch040 Awning Read-Only Boundary

Patch039 host tests passed 68/68 and TypeScript build passed. Patch040
post-merge offline validation passed 87/87, TypeScript build passed and
`git diff --check` passed.

For the Patch039/Patch040 awning evidence path:

- `REAL_HOMEY_READ_ONLY_CAPTURE=NOT_RUN`;
- `HOMEY_MUTATION=NOT_RUN_AND_PROHIBITED`.

```text
Patch038A light write runtime
!=
Patch039/Patch040 awning read-only evidence
```

```text
initial ping / X-Homey-ID identity
!=
PAT authenticated manager read success
```

```text
READ_ONLY_EVIDENCE
!= COMMAND_ELIGIBILITY
!= PRIVATE_ACTION_AUTHORIZATION
!= EXECUTION_READINESS
!= ASYNC_DISPATCH
!= HOMEY_REQUEST_ACCEPTED
!= AUTHORITATIVE_POST_COMMAND_STATE
```

## Patch041 Runtime Causality Boundary

Patch041 merged through PR #63 and its merged firmware was flashed. The bounded
post-merge read-only diagnostic established:

```text
Homey Remote HTTP 200 / TLS error 0
-> PATCH041 homey_to_cloud_close / ESP_OK
-> Cloud user/me HTTP 200 / response_received=true / TLS error 0
-> Homey runtime still ready
```

The exact Cloud diagnostic transport line is present in the allowlisted serial
evidence between the accepted and released `patch031_diagnostic` network-phase
events. The v6 harness aggregate `NOT_PASS` is a matcher false-negative
(`mode=CLOUD` expected versus emitted `endpoint=CLOUD`), not a runtime
failure.

- runtime causality: `PASS`;
- Homey mutation: `NOT_RUN_AND_PROHIBITED`;
- Flow: `NOT_RUN`;
- Advanced Flow: `NOT_RUN`;
- Patch039/Patch040 real Homey awning read-only capture: `NOT_RUN`.

## Patch042 Completion Boundary

Patch042 is merged and offline-validated through PR #65.

- merged main:
  `b02ce842113183b10648510eda1b030b2d46853a`;
- merged tree:
  `4eb96a16c558f34947729f11f3a60341b85a0d4a`;
- TypeScript build: `PASS`;
- tests: `95 / 95 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `d9566985258294c114261222077fa0684d4a10e5e82afaa2d41800d2a30ecaa1`;
- real Homey awning read-only capture: `NOT_RUN`;
- Homey mutation: `NOT_RUN_AND_PROHIBITED`;
- Flow execution: `NOT_RUN`;
- Advanced Flow execution: `NOT_RUN`;
- firmware change: `NONE`;
- command eligibility or authorization promotion: `NONE`.

The Patch042 local candidate path is superseded for this installation by the
Internet/Athom-only Patch043/Patch044 path and must not be run operationally.


## Patch042A Reconciliation Model

Patch042A is documentation-only, bounded, self-finalizing and non-recursive. It
is based on verified Patch042 merge
`b02ce842113183b10648510eda1b030b2d46853a`, records only already-accepted
merge/offline-validation facts, and does not run Homey or firmware.

It does not preclaim its own future source commit, PR or merge SHA. After its
later verified merge, do not create another documentation-only patch solely to
record Patch042A's own merge identity.

## Patch043 Completion Boundary

Patch043 is merged and offline-validated through PR #67.

- merged main:
  `6f212db823efd507b1892e718401abbcf3e8b3db`;
- merged tree:
  `c8addf7cbadf5a76265ae33cf2ec02cfa7548228`;
- TypeScript build: `PASS`;
- tests: `101 / 101 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `268bd4a05868d58a55abcdb10cf82e38178091bdb7838b6fc0317019f21c0595`;
- account discovery contract: Athom OAuth only, `local:false`;
- Homey Pro strategy: exactly `remoteForwarded`;
- Homey Cloud strategy: exactly `cloud`;
- local address/PAT/mDNS/LAN/USB fallback: `FORBIDDEN`;
- live OAuth: `NOT_RUN`;
- live remote Homey list: `NOT_RUN`;
- live remote device read: `NOT_RUN`;
- Flow/Advanced Flow read: `NOT_RUN`;
- Homey mutation: `NOT_RUN_AND_PROHIBITED`.

Patch042 remains historical completed work and is not reopened. Its local
runtime path is not operational for this installation.


## Patch043A Reconciliation Model

Patch043A is documentation-only, bounded, self-finalizing and non-recursive. It
is based on verified Patch043 merge
`6f212db823efd507b1892e718401abbcf3e8b3db`, records only accepted
merge/offline-validation facts and the permanent Internet/Athom-only policy,
and does not run OAuth, Homey or firmware.

It does not preclaim its own future source commit, PR or merge SHA. After its
later verified merge, do not create another documentation-only patch solely to
record Patch043A's own merge identity.

## Patch044 Completion Boundary

Patch044 is merged and offline-validated through PR #69.

- merged main: `8ac1c8554f0eefbd4922af110bc419b4de6e1045`;
- merged tree: `f84a27c781c0a7870f4e318ee05719d8c5dfab2c`;
- tests: `104 / 104 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `a2b84d29360b1ddf757a735c606546d2c6045a9fa6c1c0eb2bc94877319dc8ed`;
- browser login side effect: `FORBIDDEN`;
- official `AthomCloudAPI` + CLI `AthomApiStorage`: `REQUIRED`;
- `isLoggedIn()` gate: `REQUIRED`;
- local discovery/PAT/fallback: `FORBIDDEN`;
- live Athom access: `NOT_RUN`;
- Homey mutation: `NOT_RUN_AND_PROHIBITED`.

## Patch044A Reconciliation Model

Patch044A is documentation-only, bounded, self-finalizing and non-recursive.
After its later verified merge, no additional documentation-only patch is
required solely to record Patch044A's own merge identity.

## Patch045 Completion Boundary

Patch045 is merged and offline-validated through PR #71.

- merged main:
  `05af7a714324f376f480b12ee0298c9ad2c00636`;
- merged tree:
  `d9e1f603dc700ff0347028fae3b060d215fdf83d`;
- tests: `106 / 106 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `c4d573bcad8f40c2c58085d28672b0bff1c7c74587f399a8a1bcecb3b6e484ca`;
- current Node 24 global npm root as sole authority: `REMOVED`;
- explicit compatible CLI override: `SUPPORTED`;
- actual `homey` executable/symlink ancestry: `SUPPORTED`;
- Homebrew/npm/NVM/FNM/Volta/ASDF bounded roots: `SUPPORTED`;
- accepted package name: exactly `homey`;
- required OAuth storage and `homey-api` dependency: `REQUIRED`;
- live Athom access: `NOT_RUN`;
- browser login: `NOT_RUN_AND_FORBIDDEN`;
- local Homey discovery/PAT/mutation: `FORBIDDEN`.

## Patch045A Reconciliation Model

Patch045A is documentation-only, bounded, self-finalizing and non-recursive.
After its later verified merge, no additional documentation-only patch is
required solely to record Patch045A's own merge identity.

## Patch046 Completion Boundary

Patch046 is merged and offline-validated through PR #73.

- merged main:
  `760920ee4e8484a8577c38f11a67dbca780529e9`;
- merged tree:
  `71ff31e48299fa5cf3009008f81548ffc43d5ed1`;
- tests: `108 / 108 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `e3e133afad6c69eb9f26209c2f79fd929cbb69e6d78287d1f6832bee0b8e6d37`;
- Homey API package: exact project-pinned `3.19.1`;
- Homey CLI package dependency: `NONE`;
- OAuth store source: `settings.json::homeyApi`;
- OAuth store writes: `FORBIDDEN`;
- automatic token refresh: `false`;
- Patch044 `isLoggedIn()` gate: `PRESERVED`;
- remoteForwarded/cloud-only strategy: `PRESERVED`;
- live Athom access: `NOT_RUN`;
- local discovery/PAT/browser login/mutation: `FORBIDDEN`.

## Patch046A Reconciliation Model

Patch046A is documentation-only, bounded, self-finalizing and non-recursive.
After its later verified merge, no additional documentation-only patch is
required solely to record Patch046A's own merge identity.

## Patch047 Completion Boundary

Patch047 is merged and offline-validated through PR #75.

- merged main:
  `fcd06a507f7ed18cd992064e4c0e566949f0d0c1`;
- merged tree:
  `024881d1039d74afab44216e71c10a835149a7da`;
- tests: `110 / 110 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `cdf92b0e66e656651b1967d69ce4dc6f22a8505386ae6f8aedec179a844f3721`;
- exact Homey API: `3.19.1`;
- adapter is a true subclass of
  `AthomCloudAPI.StorageAdapter`: `REQUIRED_AND_VERIFIED`;
- real pinned constructor accepts inherited store: `PASS`;
- OAuth store `set()`: `FORBIDDEN`;
- automatic token refresh: `false`;
- Patch044 `isLoggedIn()` gate: `PRESERVED`;
- remoteForwarded/cloud-only strategy: `PRESERVED`;
- local discovery/PAT/browser login/mutation: `FORBIDDEN`;
- live Athom access during Patch047: `NOT_RUN`.

## Patch047A Reconciliation Model

Patch047A is documentation-only, bounded, self-finalizing and non-recursive.
After its later verified merge, no additional documentation-only patch is
required solely to record Patch047A's own merge identity.

## Durable Reconciliation Model

Patch041A completed as documentation-only, bounded, self-finalizing and
non-recursive through PR #64 at verified stable main
`85ff9d0a5da95ac086ae396c6cf16ce0b02961f3`. No additional state-lock is
required solely to record that merge.

The separate stale current-tense wording in
`docs/architecture/HOMEY_INVENTORY_CONTRACT.md` remains architecture
documentation debt outside Patch041A.


## Patch048 Completion Boundary

Patch048 is merged and offline-validated through PR #77.

- merge: `4c35c08b421aaf9099dde80af51abc80e0b7acbb`;
- merge tree: `a1a6b1e2675d13ee5833e0fd6cb5e36b9f84f534`;
- validated tree: `a1a6b1e2675d13ee5833e0fd6cb5e36b9f84f534`;
- merged tree equals validated tree: `PASS`;
- tests: `114 / 114 PASS`;
- validator exit: `0`;
- validation log SHA-256:
  `546a3b11b7b97081c5816d6af8b8f4690b035b3017b06718ee6277880b2f8496`;
- API v2 local/platformVersion 1 + remoteUrl: `cloud`;
- API v3 local + remoteUrlForwarded: `remoteForwarded`;
- API v3 cloud + remoteUrl: `cloud`;
- local/LAN/mDNS/PAT fallback: `FORBIDDEN`;
- live Homey access during implementation/validation: `NOT_RUN`;
- mutation: `NOT_RUN_AND_PROHIBITED`.

## Patch048A Reconciliation Model

Patch048A is documentation-only and self-finalizing. After its later verified
merge, do not create another documentation-only patch solely to record
Patch048A's own merge identity.

## Patch050 Completion Boundary

Patch050 is complete and merged through PR #81 at `d1305c81c84bf78895edb7f2548755a94eac11ec` with
merged/validated tree `eaaac97104267c81f4de4e1a9e993007c6e1389c`. Source commit `542e7381e2892169190ec6966f54d0b7115a13c7` and final
PR head `35e366ca12363daa3d5e9eb4e43e5c7da4e899d5` passed the accepted `124 / 124` offline-validation
boundary. The runtime permits one HTTP-401-triggered manual OAuth refresh with
token rotation confined to process memory. `autoRefreshTokens=false`, OAuth
disk writes, browser login, LAN/mDNS/PAT/local fallback, Homey mutation and
firmware changes remain forbidden. Live refresh/device-read remain `NOT_RUN`.

## Patch050A Reconciliation Model

Patch050A is documentation-only, bounded, self-finalizing and non-recursive.
After its later verified merge, do not create Patch050B or another
documentation-only patch solely to record Patch050A's own merge identity.

## Patch051 Completion Boundary

Patch051 is complete and merged through PR #83 at `38e2cef7849085670fbf21c1bae3ca489cd84b5a`.
Source commit `b3b8e6f5b3cbb060ae3735819edadf9aa753c3a6` and final PR head `3b590d96a7f8bdd5986cc3a2ab4aabb7efa879c0` passed the
accepted ESP-IDF v6.0.1 build-validation boundary. Merge tree `0e2836e1e2266e0d45789fd2e7df198dfff52287`
equals the validated final PR tree `0e2836e1e2266e0d45789fd2e7df198dfff52287` exactly.

Patch051 adds only bounded private read-binding provisioning for `awning_1`,
`awning_2` and `awning_3` into the selected-Homey-bound `homey_alias_v1` store.
Raw Homey identifiers remain outside Git. Homey mutation, awning write/control,
Flow/Advanced Flow operation and firmware runtime/flash remain `NOT_RUN` or
`NOT_IMPLEMENTED` as applicable.

## Patch051A Reconciliation Model

Patch051A is documentation-only, bounded, self-finalizing and non-recursive.
It records the verified Patch051 merge and build-validation identity. After its
later verified merge, do not create Patch051B or another documentation-only
patch solely to record Patch051A's own merge identity.

## Patch052 Completion Boundary

Patch052 is complete and merged through PR #85 at `93f7cb206b67609c5c8a5539686c53afab6d0c4d` with tree
`47ca3ccdf7a9c227df821cde6103df73b50c0376`. Source/security/write-gate/arbitration review, canonical ESP-IDF
`v6.0.1` build and matched-baseline build are `PASS`; the matched firmware-size
delta is `0` bytes. Patch052 runtime validation, flash, serial and Homey
operations remain `NOT_RUN`.

## Patch052A Reconciliation Model

Patch052A is documentation-only, bounded, self-finalizing and non-recursive. It
records the verified Patch052 merge and accepted evidence. After its later
verified merge, do not create Patch052B or another documentation-only patch
solely to record Patch052A's own merge identity.
