# External state and unresolved gates

Snapshot reconciled 2026-12-26 against the repository and recorded evidence.
This is not a live device inspection or a new operation authorization. Verify
actual Git refs for every task; update this document only for changed durable
external facts, not each commit.

## Source lineage (reference, not installed image)

- At migration audit, `main` was `771a91dde97789b0473f930ac6d5ab79b8b8705f`,
  tree `94038248c3520b1d040f0e41af89fc091488bcb6`, merged
  [PR #118](https://github.com/lillknurra/ESP32-Homey-Wall-Panel/pull/118)
  on 2026-11-15 (head `58a3e963ff9a652efab289569944e3228da8d5fa`).
  This reconciles the older handoff's PR #115–117 publication record.
  PR #118 integrates Wi-Fi recovery into OTA main, not the historical factory
  candidate branch. The reported offline test-key build and focused host checks
  passed; signed app 1,904,640 bytes, minimum OTA slot 4 MiB. Inherited Patch076
  v37 roller-feedback assertion FAIL reproduced on unmodified main.
  `httpd_stop()` hard timeout unresolved; physical checks NOT RUN;
  test-key image is not production firmware.
- Patch120A (PR #116) source/offline accepted; physical RGB NOT RUN.
  Patch120B (PR #117) source/offline accepted, `PATCH120B_PRODUCTION_READY=NO`;
  never physically installed. Production signing/backup and offline artifacts
  were reported verified; actual production firmware/manifest HTTPS delivery,
  USB migration, physical OTA and rollback remain NOT RUN / NOT VERIFIED.
  Harmless Pages smoke content is not production delivery.

## Last recorded installed app — Patch120C, 2026-11-14

- Source commit `0f346d7666ebbc415c7d72ead57d9c2dc762ee35`,
  tree `5e99308e40c035d7d24b3fd2084fc182e35323f2`.
- BIN SHA-256 `95ab59747d0f3a44ae8b8f153f10b13ffb9ad0e9a426c1897e141cf03e7f188a`,
  1,817,872 bytes, app offset `0x10000`. Evidence
  `PATCH120C_APP_ONLY_FLASH_EVIDENCE_20261114.zip`, SHA-256
  `c4b17775f190cfb0e451ca2856ad4db0f5dd65ad1710f9e063326eabc22ac9ed`.
- One app-only write attempt (command exit UNKNOWN); independent full image
  verify-flash PASS; automatic watchdog reset PASS. Did not observe normal
  startup; no manual BOOT or explicit bootloader/partition/NVS write/erase
  reported. Full-flash backup was waived for that historical operation only.
- Operator reported provisioning portal failures and stale QR/logo overlap.
  `POST_FLASH_RUNTIME=OBSERVED_PARTIAL_FAILURE`;
  `WIFI_PROVISIONING=NOT_VERIFIED_SUCCESSFUL`; Homey runtime UNKNOWN;
  physical durable awning guard UNKNOWN. No movement or Homey mutation
  reported. Homey intermittent transport cause and long-term stability
  remain unestablished. Never infer physical NVS guard from compiled flags.
- Source production arm defaults for awning_2/3 are 1/1 (Patch113 lineage);
  awning_1 disabled. Explicit disarming and fail-closed runtime gates remain;
  this is not physical permission or proof of commissioning.

## Separate frozen factory candidate — Patch120D4B

NOT_INSTALLED, physical validation NOT RUN. Source
`23f9a0c414098c9f74669ed0dafeb56dbbef61ee`, tree
`23f5dbf316b3a92aa054ebf6227da8871b5671d4`; BIN SHA-256
`e2a6def023be8e830b7f1f5528da9302425e51c5f9a11594b3500217d1b94c38`,
1,824,960 bytes; intended app range `0x10000 / 0x600000`.
HTTP_STOP_HARD_TIMEOUT unresolved; runtime supervisor stack high-water
unmeasured; IRAM fully allocated. Do not substitute main's OTA integration
or an unverified/new image for this frozen candidate.

## Resume

No physical or functional follow-up is authorized by this file. Establish the
active task and new authorization. Before OTA/runtime work, reconcile exact
source, candidate, installed image, accepted evidence and relevant design.
Preserve existing unclosed risks, including historical inherited test failures,
physical NVS/backup, runtime resource margins, Wi-Fi, display and Homey guard
validation. Consult [historical handoff](handoff/HANDOFF.md),
[current-state records as of pre-migration](handoff/CURRENT_STATE.md),
[historical scratchpad](../SCRATCHPAD.md) and [OTA design](ota/PATCH120B_IMPLEMENTATION_AND_MIGRATION.md)
for scoped evidence; never infer authority from old NEXT_ACTION.
