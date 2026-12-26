# Development workflow — Project-Template 2.2 adaptation

## 1. Define and verify

Use one issue or operator-approved task with goal, scope/non-goals, base, expected
paths, acceptance checks, risks and rollback. A small isolated change may use a
PR directly. Git owns source state; [STATUS](docs/STATUS.md) owns recorded
external state, not task authorization. Check the real checkout:

```bash
git rev-parse --show-toplevel
git fetch origin --prune
git status -sb
git branch --show-current
git rev-parse HEAD
git rev-parse origin/main
```

Compare relevant accepted baseline/evidence, protect dirty operator work and
stop on conflict. Never use an archived reserve as a development checkout.
Use feature/, fix/, docs/, experiment/, or the existing patch naming convention.
A patch number is optional for new work; retain existing evidence identities.

## 2. Implement and route proportionally

Start with the configured lightweight primary agent and one bounded task. Use
routine delegation only for independent scoped work; specialist review is
appropriate for complex or high-risk OTA, OAuth, physical control, NVS,
network/RTOS, partition and cross-component logic. Keep the primary lightweight.
Never let agents edit overlapping files or inherit device authorization.
Model defaults and fallback are in [AGENTS.md](AGENTS.md) and [.codex/config.toml](.codex/config.toml).

Prefer focused source search, targeted tests and precise evidence, not repeated
reading of historical handoff. Preserve relevant failed evidence and reuse
accepted checks only for matching relevant inputs, not merely a similar patch.

## 3. Validate and review

| Risk | Examples | Minimum evidence |
|---|---|---|
| Small | Documentation, non-functional workflow | Full diff, exact scope, link/config checks, privacy review |
| Normal | Isolated firmware/UI changes | Focused host/static tests, applicable ESP-IDF build, regression review |
| Critical | OTA, provisioning, NVS, authentication, Homey or actuator control, hardware | Explicit design/safety review, offline tests/build, exact artifact identity, staged physical plan, rollback, separately authorized operation |

The [project instructions](PROJECT_INSTRUCTIONS.md), [validation workflow](docs/development/VALIDATION_WORKFLOW.md)
and domain-specific architecture/OTA rules remain mandatory whenever applicable.
An offline gate cannot establish installation, physical motion or runtime.
A missing mandatory check blocks acceptance; distinguish documentation,
packaging, static, host tests, build, firmware, runtime, integration, protocol,
hardware, synchronization and measurement. Report PASS, FAIL, INCONCLUSIVE,
NOT RUN per gate; disclose inherited failures without relabeling them PASS.

Before authorized commit/push review exact paths, full diff, secrets,
`git diff --check`, explicitly stage names, then review
`git diff --cached --name-status`, `git diff --cached --stat`,
`git diff --cached` and `git diff --cached --check`.
Prefer local Git; if remote transport is unavailable an atomic Git object/tree/
commit/ref transaction is acceptable only after equivalent exact-byte/scope
validation, verified clean baseline, approved publication and remote verification.
Use a PR with scope, evidence, limitations and rollback; verify head SHA after
push. A draft is appropriate until checks are reviewed.

## 4. Owner review, merge and release

Only merge the reviewed candidate with explicit owner approval, applicable
checks and verified main; verify merged main afterwards. Release requires
explicit approval and exact source/artifacts; if planned, prepare version,
changelog/release metadata and relevant documents in the same coherent PR when
appropriate. No mandatory separate state-lock, handoff or release-only PR;
separate release preparation is valid when genuinely needed. Preserve numbering,
tag and firmware identities. Never deploy from a branch push.

For simple documentation-only state corrections, the previously approved
exception for an explicitly authorized normal fast-forward main push remains;
this does not cover instruction/safety migrations or functional work.
Update STATUS only for durable external facts/limitations, not every Git commit.
Active tasks and PRs own progress; historical handoff/patch evidence is retained.
An issue is not COMPLETE if its own acceptance criteria are unmet; linked future
physical validation must remain explicitly unresolved.

## 5. Physical and OTA safety — separate authorization

No firmware build, flash or real-device activity is implied by workflow approval.
Every physical step follows [PROJECT_INSTRUCTIONS.md](PROJECT_INSTRUCTIONS.md)
and the [full local gate](docs/development/VALIDATION_WORKFLOW.md#full-local-gate-before-flash).
Require accepted exact source/tree, firmware SHA-256/size, actual chip, partition
layout/target range, backup/preservation decision and independent verification,
with explicit named stop conditions; do not infer runtime from an image verify.
No manual BOOT/reset, unapproved serial/NVS/erase/reboot/USB/power actions,
implicit retries, or automatic firmware installation from a package.

Before any OTA runtime experiment, perform the targeted read-only Homey startup/
transport analysis and obtain separate physical authorization. Consult
[Patch120B OTA design and activation gates](docs/ota/PATCH120B_IMPLEMENTATION_AND_MIGRATION.md)
and relevant earlier OTA evidence. Keep production and disposable test keys
separate. Reverify owner-only signed production artifacts, exact approved factory
bootloader and actual layout before USB migration; keep encrypted full-state
backup, NVS preservation and recovery evidence. Require exact HTTPS delivery
bytes, verified TLS hostname/status/no redirects, signed descriptor/version/
sequence/digest/native signature checks, staged inactive slot, first-boot
confirmation and authorized rollback validation. Do not claim hardware Secure
Boot/eFuse anti-rollback from software-only signing. Preserve Homey priority,
fail-closed update admission and durable guard behavior. Read-only diagnostics
and control are independently authorized: Internet/Athom only, no implicit
login/LAN/PAT fallback. Never commission, arm, clear the guard or move an actuator
without the explicit current operation scope and required live evidence.

## 6. Operator package and handoff

For operator-run packages retain the exact [packaging controls](docs/development/DEVELOPMENT_WORKFLOW.md#preferred-package-execution)
and [package integrity/idempotence rules](docs/development/VALIDATION_WORKFLOW.md#package-integrity-and-idempotence).
Prefer one ZIP, one apply_validate_and_collect.py, locked BEFORE/AFTER identities,
isolated mktemp, one timestamped result ZIP under ~/Downloads, cleanup, exit
status, unknown-hash stop and no implicit commit/push/flash. Headless output
must be explicitly outside the repo. No shell heredocs in operator commands.
Use bounded serial collection with approved transport: wait for matching USB
port, documented baud, timeout (normally 15 s), clean exit, no Ctrl+].
Keep private logs out of Git. Return concise accepted evidence, links, exact
artifact identities, risks and next decision; for operator steps provide a
complete Nästa prompt. No automatic follow-on tasks.
