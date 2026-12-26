# Agent instructions — ESP32 Homey Wall Panel

Conservative, evidence-driven engineering; adapted from Project-Template 2.2.
Project safety rules override generic template guidance.

## Start and scope

- Git is authoritative for source and history. The current operator-authorized
  task/issue and PR own scope and progress; [STATUS](docs/STATUS.md) owns
  recorded external installation identities and unresolved blockers, not Git refs.
- Read this file, the active task/issue and relevant sections of
  [DEVELOPMENT.md](DEVELOPMENT.md). Read STATUS for device/build/OTA/Homey work.
  Consult [PROJECT_INSTRUCTIONS.md](PROJECT_INSTRUCTIONS.md), the
  [validation workflow](docs/development/VALIDATION_WORKFLOW.md) and relevant
  architecture/OTA evidence before work in those domains. Do not load historical
  handoff, index, scratchpad or patch notes by default.
- Verify repository root, actual branch, HEAD, upstream, remote main and worktree
  before edits. The canonical operator checkout is the verified main checkout;
  isolated task branches/worktrees are permitted, archived reserve worktrees are
  not development sources. Protect user changes. Stop on ambiguous scope,
  authorization or conflicting baseline/evidence; report the exact discrepancy and
  reconcile from actual Git and accepted evidence, never guess. Never reset user changes, force-push or rewrite
  published history.
- Work on one bounded purpose with scope, non-goals, expected paths, validation,
  completion and rollback. No unrelated refactoring or automatic follow-up.

## Agent routing and token budget

- Default to one lightweight primary agent (orchestrator), low reasoning. Use
  the configured routine agent only when independent bounded documentation,
  Git metadata or repeatable checks benefit from separate context.
- Ordinary isolated implementation stays lightweight. Delegate only independent,
  non-overlapping work with concise evidence and at most two concurrent threads.
  Use the stronger specialist only for difficult cross-component, security,
  authentication, physical-control, OTA or architecture analysis/review.
  Escalate the subtask, not the whole orchestrator. Delegation adds tokens and
  never grants authority. If a configured model is unavailable, choose the
  simplest available equivalent without weakening safety or review.
- Read only the necessary files, reuse accepted checks only when relevant
  inputs/identity match, avoid repeated logs/history scans, parallelize safe
  independent read-only checks when useful and keep outputs concise.

## Non-negotiable project gates

- Waveshare ESP32-S3-Touch-LCD-4B, ESP32-S3-WROOM-1-N16R8; verify ESP-IDF
  v6.0.1 from `~/GitHub/esp-idf-v6.0.1` before build or flash. No invented hardware
  parameters or unapproved toolchain changes.
- `MANUAL_BOOT_BUTTON_USE=ABSOLUTELY_FORBIDDEN`: never press, request, suggest or
  use manual BOOT or perform/instruct manual reset. Only independently verified automatic
  ROM-entry/reset may be considered under exact current authorization; USB
  reconnect and power cycling also require explicit approval.
- Source/build/test approval is not device authorization. Flash, serial/device
  access (including read-only), NVS read/write, provisioning, erase/reset/reboot,
  Homey reads/mutations, capability commands, commissioning, guard clearing,
  actuator movement, OTA publication/activation/migration/rollback and production
  deployment require their own explicit bounded current authorization and
  accepted inputs. Stop before any unapproved action.
- Homey communication is Internet/Athom API only. Local/LAN/PAT fallback
  and implicit browser login are forbidden. Any explicit browser login, OAuth
  or settings-store change and persistent credential write/refresh require
  bounded approval and project policy. Preserve identity, fresh snapshot, capability/alias,
  explicit user action, durable motion guard, confirmation and fail-closed gates.
  Compiled arm flags, offline tests and prior READY are not physical permission.
- Keep secrets, credentials, Wi-Fi details, tokens, private device/capability
  IDs, binding/provisioning material and sensitive logs out of Git/PRs/command
  output. Sanitize evidence; production signing keys stay outside Git.
- OTA is critical: consult the exact accepted OTA design and STATUS first.
  Preserve signed image/manifest identity, verified TLS, release sequence,
  partition geometry, backup/NVS and recovery/rollback policies. Test-key
  artifacts are never production firmware. No automatic release or deploy.
- Never flash without all applicable local gates PASS and approved frozen
  source/tree, BIN digest/size, exact target/range and verification plan.
  Independent image verification is distinct from observed runtime. No manual
  BOOT/reset, extra attempts or implicit recovery. Follow the detailed validation
  and operator packaging rules.

## Quality, authorization and finish

- Keep documentation, packaging, static source, host test, build, firmware,
  runtime, integration, protocol, hardware, synchronization and measurement
  evidence distinct: PASS / FAIL / INCONCLUSIVE / NOT RUN. Preserve failed
  evidence; fail closed at the first failure where specified. COMPLETE only
  when every required gate passes, including required remote verification.
  Analyze failure evidence before proposing a fix: distinguish validator/syntax,
  build, hash and packaging failure from implementation failure. State unknowns,
  limitations and assumptions.
- Inspect full diff, exact staged paths/statistics, whitespace and sensitive data;
  stage exact paths only. Commit, push and PR creation require explicit approval
  (may be granted together). Verify remote head after push. Merge and release
  require separate owner approval after review and required checks; deployment
  and physical/external operations remain separate. No external writes or
  destructive Git actions beyond exact current authorization; permission expires
  when the bounded gate ends and never carries over. Never bypass protection.
- Use one coherent branch/PR for substantive changes; no compulsory patch
  numbers or post-merge bookkeeping patches. Small docs-only corrections may
  still use explicitly approved normal fast-forward main publication; never
  use that exception for code, security rules or physical/OTA/Homey changes.
  If a direct main push is rejected, stop; never bypass protection.
- Report changed files, actual evidence, risks, source/artifact hashes when
  relevant, and next decision. No follow-up starts without current approval.

## ChatGPT ↔ Codex

The default remains manual copy/paste (`CHATGPT_CODEX_HANDOFF_MODE=MANUAL_COPY_PASTE`):
ChatGPT analyzes evidence and scopes tasks with the operator, separates proven
causes from hypotheses and reviews Codex results. Codex implements/tests only
within scope in the verified checkout; the operator manually transfers prompts
and results, decides and performs/authorizes protected physical operations.
Use the active issue/task and PR summary rather than duplicated handoff files.
When an operator step is needed, provide complete copy/paste commands (no shell
heredocs), expected result, pass/fail criteria, exact evidence to return and a
`## Nästa prompt` block with model, reasoning level, approximate token burden
and escalation criteria. Codex continuation text is a suggestion, not approval.
A different workflow needs explicit operator choice. The old
`.codex-handoff/NEXT_TASK.md` and `.codex-handoff/LAST_RESULT.md` are deprecated:
do not automatically read/write/use them or related run-next launchers.
