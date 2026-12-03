# Project Rules

This file is ready-to-use shared repository guidance. Resolve the repository's commands and protected paths from live project state; do not leave template placeholders or assume they are always the same across repositories. Managed Harness requires the default branch to be named `main` (see Mandatory Governance Routes).

## Authority And Data Protection

Preserve the current host's effective instruction discovery and precedence. Project rules and action authorization govern every route. Preserve unrelated local work. Important local data needs explicit owner approval before deletion, overwrite, or move.

## Delivery Autonomy

Landing policy: `.harness/landing-policy.json`. Without that file, or while it says `"landing": "owner_each_time"`, every push, merge, deployment and cleanup stays under the owner's instruction at the time. The owner sets `"landing": "epic_grant"` once the repository meets `delivery-harness/references/branch-promotion-contract.md#epic-landing-grant`, starting from `delivery-harness/assets/templates/LANDING_POLICY.template.json`; one grant per Epic then covers the actions that grant names. The parent reads the file from the frozen `main` base, so a change takes effect only after it lands on `main` under the owner's own instruction.

## Project Quick Reference

Project-owned facts: resolve from live project state before finishing bootstrap.

- Stack and toolchain: Windows 10+ (x64) system-tray app that switches the machine's Wrangler OAuth profile and drives the Wrangler CLI (4.130.0+); shipped as one signed `.exe` through GitHub Releases (`README.md`).
- Package / directory map: `README.md` (user guide), `SECURITY.md`, `release-notes-v0.3.0-beta.1.md`, `docs/` (Harness records). No application source, package manifest or build script is tracked in this checkout.
- Domain invariants and protected paths: never read, store or upload Wrangler OAuth tokens, Cloudflare API tokens, passwords or browser cookies; no telemetry; account state stays in Wrangler's own `~/.wrangler` (`README.md`).

## Skill Activation

Use this suite when the user explicitly requests a named skill, assigns delivery of an entire Epic, or continues that workflow.
A `$skill-name` invocation or a natural-language request naming the skill qualifies; discussing a skill does not.
“Finish this Epic” requests Harness delivery through verified closeout, including applicable PRD and UI stages. “Review this Epic’s UI” ends at UI review.
Required checks and dependencies stay within that requested outcome. A new top-level stage needs an explicit request.
Installed skills, seeded instructions, product documents and existing PLAN/RUN files do not activate a workflow.
For ordinary tasks, follow effective host and repository instructions plus the user's request.
Do not run Harness routing, document sync, Epic/index updates, template audits or PLAN/RUN solely because these instructions exist.
Existing data protection and action authorization still apply.

Resolve `delivery-harness/` references against the observed installed delivery-harness skill root, not a presumed target-local `skills/` directory.

## Harness Version

- Shared installation: Harness `5.2.0` from source commit `ba48c75bd7b08167fd4cd0589dd6e93fcbc8d4c7` (no `v5.2.0` tag), installed `2026-12-02` under `C:/Users/mps19/.agents/skills`.
- Five-skill contract SHA-256: `527cb585b29ece98719454263e1de8891b2a0d762d4576ca22fc7819017e92ca`.

## Runtime Boundary

- This entry contains boundaries and routes. Preserve the current host's effective instruction discovery and precedence.
- Within an explicitly requested workflow, apply `delivery-harness/references/delegation-contract.md` before dispatch. Repository instructions assign roles; active host configuration selects provider, model, effort and fallback. T3 Code uses its active profile. Verify actual launch/result identity. One writer owns each checkout, including the parent. Preserve required independent review on the exact candidate.
- The actual frontend author reads the complete pinned `frontend-design` SKILL.md and applicable project design skills in its own context; verify the full-tree pin independently.
- Explicitly requested managed execution uses `delivery-harness/references/runtime-adapters.md` for observed capabilities, authorization, isolation and results. Direct work creates no PLAN/RUN or worker topology unless required by the repository or user. Managed rules apply only after routing into PLAN/RUN.

## Required Reading

These reading requirements apply only within an explicitly requested skill workflow.

- Before any managed Product Delivery Harness work, the session reads the managed PLAN/RUN owners in **Mandatory Governance Routes** and the installed `delivery-harness` SKILL.md (the orchestration skill itself, loaded as a skill rather than a table slot); the Skill Bindings table below pins the stage-slot skills the harness dispatches, and their pinned SHA-256 hashes are verified by `delivery-harness/scripts/check_skill_bindings.py`.
- Before any product-affecting direct work, the session reads the affected sections of `docs/product/PRD.md` plus every document `docs/DOCUMENTS.md` names for that scope (retained wireframes, design package, architecture). A named source that does not exist yet is reported, not skipped.
- Skipping this reading is a blocking review finding: a change built on unread contracts is not a completed change.

## Skill Bindings

| Slot | Stage | Bound skill | Pinned SHA-256 |
| --- | --- | --- | --- |
| ui_design | approved Product Definition → UI intake, directions, HiFi, approval | `ui-design-builder` | `d7bb20364192e9180de095a535affe523d929d1b7287c5cbf69ea6e46a0f95f7` |
| style_integration | approved PRD and selected direction → page theme and connected HiFi target | `frontend-design` | `fd14eb2fcb59fde11d9e75501995f1a08f21beaedf0ec407c4d44a954dd0eef3` |
| design_compilation | frozen design-system pair | `design-system-compiler` | `b7bdd66c779be1a3385b3c58485bca3d9261cc731a8e0610825950b53215bab5` |
| frontend_implementation | implementation missions | `frontend-design` | `fd14eb2fcb59fde11d9e75501995f1a08f21beaedf0ec407c4d44a954dd0eef3` |
| ui_quality_verification | authorized HiFi review / consolidated UI acceptance | `impeccable` | `97f6246cccf374eb70b50b6b759e97a2a56b4bf8937489a259b32da5a161c7b7` |
| code_security_verification | fresh unified code-security review before final regression and closeout | `delivery-harness/references/security-review.md` | `76daddfbf41c19df91bef09697901d96d9da6eb8f523b6a73b5931d64bb633a2` |
| web_platform_guidance | optional: Modern Web Guidance for HiFi authoring and frontend implementation | `pending` | `pending` |

The six required slots were resolved on 2026-11-05 with the owner-approved installed-skill defaults; the optional `web_platform_guidance` slot stays `pending`. Before each stage, observe installed skill trees, obtain the owner's exact choices and side-effect authorization, and verify full-tree SHA-256 pins with `delivery-harness/scripts/check_skill_bindings.py`. `pending` is valid only outside the checked stage. The `code_security_verification` slot binds `delivery-harness/references/security-review.md` and that file's SHA-256; it grants no implementation or lifecycle authority. Use `--stage product-definition`, `--stage ui-design`, `--stage design-compilation`, or `--stage backend` for proven headless scope; omit `--stage` for full UI delivery or unknown scope. Recheck at every stage change. Impeccable is not a Harness read-only reviewer. External frontend skills grant only their documented modes; side effects require separate authorization under `delivery-harness/references/verification-gates.md`. Optional Modern Web Guidance uses `delivery-harness/scripts/modern_web_guidance.py --pin` and `delivery-harness/references/frontend-visual-inputs.md#modern-web-guidance`.

## Engineering Principles

When a principle applies, read `delivery-harness/references/engineering-principles.md`. These 24 principles grant no action; repository rules and Harness contracts win. Name a principle when it changes a decision.

- Core: simplify, model the data first, test premises, and serve the experience.
- Architecture: model the domain, validate boundaries, isolate shared state, and make retries safe.
- Verification: prove behavior on real artifacts, fix causes, and explain measurements.
- Delegation: bound context and proceed within recorded authority.
- Meta: encode repeated lessons in structure.

At each stage's decision point, ask its row in `delivery-harness/references/stretch-prompts.md`: 100 times faster, larger or smaller. The answer changes the design, never the scope.

## Deployment

No deployment configuration is established by this context refresh. Read the current project configuration and applicable deployment contract before any deployment. Verify separate preview and production resources and exact deployed identity. This record grants no external action.


## Mandatory Governance Routes

These routes apply only within an explicitly requested skill workflow. Ordinary tasks do not run them.

Read the complete named section before the action named by its trigger. The route is mandatory; an owner file's rules cannot be widened by this entry.

| Trigger | Complete rule owner |
| --- | --- |
| Explicit invocation of a skill in this suite | `delivery-harness/references/governance/task-and-handoff.md#project-entry-and-current-work` |
| Task start; significant edit, commit, merge, branch switch, or observed external change | `delivery-harness/references/governance/task-and-handoff.md#repository-change-checkpoints` |
| Completion or handoff | `delivery-harness/references/governance/task-and-handoff.md#handoff-documentation-audit` and `delivery-harness/references/governance/task-and-handoff.md#consumer-completion` |
| Local deletion, overwrite, or move | `delivery-harness/references/governance/development-rules.md#protect-local-data` |
| Implementation or repair | `delivery-harness/references/governance/development-rules.md#keep-changes-simple` and `delivery-harness/references/governance/development-rules.md#consumer-core-development-principles` |
| New or changed documentation | `delivery-harness/references/governance/development-rules.md#document-writing` |
| A task introduces or retires a local-only file class | `delivery-harness/references/gitignore-contract.md` |
| A task adds a hash-bound file class or root | `delivery-harness/references/gitattributes-contract.md` |
| Product requirements, architecture, UI impact, redesign, pricing, or partner channel | `delivery-harness/references/governance/product-contracts.md#consumer-keep-product-contracts-current` |
| Pricing, paid access, purchase-gated features, or outside sellers | `delivery-harness/references/project-operating-rules.md#monetization-and-partner-channels` |
| Branch, commit, integration, archive, publication, cleanup, or protected-branch landing | `delivery-harness/references/governance/managed-delivery.md#git-safety` |
| Managed PLAN/RUN | `delivery-harness/SKILL.md`, `delivery-harness/references/governance/managed-delivery.md#managed-product-delivery-harness-runs`, and `delivery-harness/references/project-operating-rules.md#managed-product-delivery-harness-runs` |
| Deployment model, verification, or platform move | `delivery-harness/references/deployment-contract.md#deployment-contract` |
| External setup and measurement sources | `delivery-harness/references/project-operating-rules.md#external-setup` |
| Review or acceptance claim | `delivery-harness/references/governance/managed-delivery.md#review-guidelines` |

The Epic and index record observed work; neither record grants product approval, marks a test PASS without evidence, or authorizes a commit, branch, install, push, deployment, cleanup, publication, or external action.
