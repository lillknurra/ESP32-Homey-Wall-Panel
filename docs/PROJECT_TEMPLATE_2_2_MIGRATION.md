# Project-Template 2.2 migration — wall panel

## Purpose and scope (2026-12-26)

Adopt [Project-Template 2.2](https://github.com/lillknurra/Project-Template/tree/1e049f0be639b4d37b4b556b7a57aaebcfb325ae)
from its audited main commit `1e049f0be639b4d37b4b556b7a57aaebcfb325ae`.
This is a separately approved 1.x-style documentation/tooling migration, not
a bootstrap overwrite, firmware release or physical operation. Wall-panel base
`771a91dde97789b0473f930ac6d5ab79b8b8705f` (PR #118), tree
`94038248c3520b1d040f0e41af89fc091488bcb6`; the recorded physical image and
frozen candidate differ from main. The owner-approved task defines this scope.

Remote inventory: main plus 85 other branches (including gh-pages), nine open
older PRs (#90, #91, #92, #103–106, #108, #109). Preserve all branches/PRs;
do not infer that an old experiment should resume. The clean isolated main
clone matched remote main; the owner's Mac worktree was not inspected or
modified. The dated old handoff omits PR #118's merge, reconciled from Git and
the accepted PR evidence in STATUS; no change to physical status is inferred.

## Concrete migration map

| Existing wall-panel process | 2.2 adoption / owner |
|---|---|
| AGENTS + START_PROMPT + MASTER_INDEX mandatory chain | AGENTS + active task + relevant DEVELOPMENT; STATUS and project-specific evidence on demand |
| PROJECT_INSTRUCTIONS | Retain hardware/IDF/operator rules; update only task/baseline ownership |
| Separate development/validation workflows | DEVELOPMENT owns generic lifecycle; existing packaging and validation requirements remain normative |
| CURRENT_STATE + HANDOFF + AI_MEMORY + MASTER_INDEX | STATUS for external identities/unknowns; task and PR own active progress; historical text and paths retained |
| SCRATCHPAD + patch/history docs | Retain unmodified as evidence and roadmap history; no mandatory full read or implicit authorization |
| Manual ChatGPT/Codex transfer | Preserve manual copy/paste and operator decision; compact task/PR evidence; no automatic handoff files |
| Sequential micro-gates and post-merge lock patches | One coherent reviewable task/PR, proportional offline checks, grouped explicit commit/push/PR approval; separate merge/release/device decisions |
| No project-scoped model routing | Adopt template config and two profiles; lightweight orchestrator/routine, opt-in specialist, two-thread cap, available-model fallback |
| Legacy patch-specific scripts | Keep intact at existing paths; historical exact-status validators must be used only with their matching historical baseline, current host tests when relevant |

Changed paths: AGENTS, DEVELOPMENT, README, PROJECT_INSTRUCTIONS, START_PROMPT,
four historical handoff headers, development-workflow precedence header,
STATUS, this migration record, the three Codex TOMLs and PR template.
No firmware, CMake, partitions, release artifacts, SDK config, dependencies,
hardware design, validators, test fixtures or Homey behavior change. No
template bootstrap or template CI is transplanted. No license change.

## Safety preservation matrix

| Requirement | Effective location / evidence |
|---|---|
| ESP-IDF v6.0.1, board, no guessed pins/timings | AGENTS; PROJECT_INSTRUCTIONS unchanged safety text; docs/hardware |
| Exact BEFORE/AFTER, idempotent packages, restricted scope, bounded logs, no shell heredoc, no Ctrl+] | DEVELOPMENT §6; existing DEVELOPMENT_WORKFLOW packaging and VALIDATION_WORKFLOW retained |
| Physical operations explicitly gated; no manual BOOT/reset; verified automatic entry only | AGENTS non-negotiable gates; PROJECT_INSTRUCTIONS; full local flash gate |
| Source/build vs byte verification vs runtime | AGENTS evidence classes; VALIDATION_WORKFLOW; STATUS records UNKNOWN/NOT RUN and inherited FAIL |
| SHA-256, source/tree, byte size, exact approved range and independent verification | DEVELOPMENT §5 and STATUS; frozen original historical handoff |
| Production OTA release, signed image and trust anchor, actual layout, encrypted backup, NVS retention, staged rollback and measured resources | DEVELOPMENT §5; unchanged docs/ota/PATCH120B_IMPLEMENTATION_AND_MIGRATION.md plus scoped OTA evidence; no new publication |
| Athom internet only; protected OAuth, no LAN/PAT/implicit login, no live Homey without exact consent | AGENTS; DEVELOPMENT §5; architecture contracts preserved |
| Awning explicit user action, READY/identity/fresh snapshot, durable guard, direction/confirmation and no implicit retry or motion | AGENTS; DEVELOPMENT §5; current arm defaults and UNKNOWN physical guard in STATUS; unchanged source and historical evidence |
| Approval does not carry over; no unauthorized merge/release/device operations | AGENTS and DEVELOPMENT; no automated operator/agent action |

## Estimated context/token savings

Measured Unicode character counts at the audited base vs proposed files.
Old minimum startup set: AGENTS, START_PROMPT, PROJECT_INSTRUCTIONS,
MASTER_INDEX, HANDOFF, CURRENT_STATE, AI_MEMORY, SCRATCHPAD and both development
workflows = 290,765 characters (~72,700 tokens at 4 chars/token), excluding
architecture/history listed by the old index. New routine AGENTS + DEVELOPMENT:
14,895 characters (~3,720 tokens), ~95% smaller. Adding STATUS: 19,056
(~4,760 tokens), ~93% smaller. Adding PROJECT_INSTRUCTIONS and unchanged
VALIDATION_WORKFLOW: 25,647 (~6,410 tokens), ~91% smaller, before scoped domain
evidence. The new start prompt is optional, not another required read.

These are rough input-context estimates, not measured tokenizer counts, usage
billing, or guaranteed cost savings. Actual reading scope, caching, model and
reasoning, test outputs and specialist context dominate actual usage; critical
work must still read its relevant safety evidence. The current two model
profiles are template defaults, not automatic model switching or guaranteed
availability. Prefer one agent for simple work; do not delegate simply because
a profile exists.

## Delivery, verification and rollout

1. Audit/pin both repository baselines, reconcile source/evidence and inventory.
2. On one isolated docs branch, implement the map above; leave all legacy
   evidence intact apart from explicit historical headers.
3. Validate complete scoped diff and staging; prove historical body/content
   preservation, unchanged firmware/config/OTA/validation/test files, Markdown
   links for new entrypoints, TOML parsing and profile consistency, privacy and
   no accidental delete/truncation. Do not execute legacy historical validators
   against unrelated current source, build firmware or operate hardware for
   this process-only task.
4. Commit/push and open the approved review PR; verify remote ref matches.
   Stop for owner merge review. No physical/release gate is satisfied by this PR.
5. After separately approved merge, verify main and use the new entrypoint on
   the next separately authorized task. Check model availability in the actual
   Codex client and adapt only if needed. No auto-start of Patch120 or other
   implementation.

Rollback: reject/close the PR before merge or revert the documentation/tooling
commit via a reviewed ordinary Git revert after merge. Preserve Git history,
all source and the actual device state; no force push, no device rollback.
