# Project Rules

This file is ready-to-use shared repository guidance. Resolve the repository's commands and protected paths from live project state; do not leave template placeholders or assume they are always the same across repositories. Managed Harness requires the default branch to be named `main` (see Mandatory Governance Routes).

## Skill Activation

Use this suite when the user explicitly requests a named skill, assigns delivery of an entire Epic, or continues that workflow.
A `$skill-name` invocation or a natural-language request naming the skill qualifies; discussing a skill does not.
“Finish this Epic” requests Harness delivery through verified closeout, including applicable PRD and UI stages. “Review this Epic’s UI” ends at UI review.
Required checks and dependencies stay within that requested outcome. A new top-level stage needs an explicit request.
Installed skills, seeded instructions, product documents and existing PLAN/RUN files do not activate a workflow.
For ordinary tasks, follow effective host and repository instructions plus the user's request.
Do not run Harness routing, document sync, Epic/index updates, template audits or PLAN/RUN solely because these instructions exist.
Existing data protection and action authorization still apply.

## Harness Version

- Shared installation: Harness `1.6.1` from tag `v1.6.1` (`cb19d071fe118157a67c71eff11c8c54f4c2d4e7`), installed `2026-11-23` under `C:/Users/mps19/.agents/skills`.
- Five-skill contract SHA-256: `4f80f1ccf1c2e6bdd474a91414a92d7f72c39ce7d2789ca3f08d12cc064fd1a3`.
- Surfaces: the PRD Shape track is one of `web`, `app`, `agent`, `tool`, `content`; release targets and presence surfaces follow `delivery-harness/references/surface-catalog.md`. External setup and Measurement Sources belong in `docs/DEPLOYMENT.md`, which does not exist yet because no deployment is configured; the activation record is retired.
- Resolve `delivery-harness/` references, `--skill-dir` and `--skills-root` from the shared installation.
- Preserve unresolved bindings, product approvals, original PLAN/RUN pins and their evidence. This adoption does not resume a RUN.
- Active workers finish on their pinned bundle. New dispatch needs fresh capability checks; loaded session identity remains unobserved.
- Each new review stage gets at most two passes: the initial review and one targeted re-check after one consolidated repair. A defect found after that is fixed in isolation and gets a scoped review of the repair only. Preserve historical review budgets.
- Keep one current PRD. New product rounds use an Epic-aligned PRD delta and the Ambition contract. A new round may add the At a Glance `Delivery profile` and `Shape` rows and a `## Growth Contract`; legacy packages remain valid.

## Runtime Boundary

- This file is the entry. It contains authority boundaries and routes, not complete procedures. Preserve the current host's effective instruction discovery and precedence.
- Within an explicitly requested skill workflow, apply `delivery-harness/references/delegation-contract.md` before assigning work to another executor or launching one. Resolve worker identity, model, effort, fallback and delegation from effective agent configuration and AGENTS instructions. Verify actual launch/result identity. The actual frontend author reads the complete pinned `frontend-design` SKILL.md and applicable project design skills in its own context; verify the full-tree pin independently. Fresh independent review binds the exact candidate. One writer owns each checkout, including the parent. Preserve required independent review and configured execution choices.
- For explicitly requested managed execution, use the general runtime adapter reference (`delivery-harness/references/runtime-adapters.md`) for observed capabilities, authorization, isolation and result contracts. Host policy supplies role/model and explicit bridge bindings; shared skills supply no provider-specific model default. External execution retains its own authorization and capability checks.
- The managed-run rules (`delivery-harness/references/project-operating-rules.md#managed-product-delivery-harness-runs`) apply only after the Harness routes work into PLAN/RUN. Explicitly requested Harness direct work follows the shared principles, Git safety, and verification rules without creating Harness state, missions, workers, or worktrees unless the repository or user requires them.
- Preserve unrelated local work. Important local data needs explicit owner approval before deletion, overwrite, or move.
- Give every new child fresh context and a scoped packet. State `max_message_bytes` and check the complete UTF-8 message before launch.

## Required Reading

These reading requirements apply only within an explicitly requested skill workflow.

- Before explicitly requested managed Product Delivery Harness work, the session reads the managed PLAN/RUN owners in **Mandatory Governance Routes** and the installed `delivery-harness` SKILL.md (the orchestration skill itself, loaded as a skill rather than a table slot); the Skill Bindings table below pins the stage-slot skills the harness dispatches, and their pinned SHA-256 hashes are verified by `delivery-harness/scripts/check_skill_bindings.py`.
- Before any product-affecting direct work, the session reads the affected sections of `docs/product/PRD.md` plus every document `docs/DOCUMENTS.md` names for that scope (retained wireframes, design package, architecture). A named source that does not exist yet is reported, not skipped.
- Skipping this reading is a blocking review finding: a change built on unread contracts is not a completed change.

## Skill Bindings

The delivery flow binds stage slots, not fixed skill names. This table binds the project's installed skills to those slots; updating it to adopt a new skill is a project edit, not a harness change, and a bound skill inherits the same modes, frozen sources, and review gates as the default.

| Slot | Stage | Bound skill | Pinned SHA-256 |
| --- | --- | --- | --- |
| ui_design | approved Product Definition → UI intake, directions, HiFi, approval | `ui-design-builder` | `aa164e7110e26860b6a1d72e1b50df3876748c70deffeef835d3bef7fc60ba7c` |
| style_integration | approved PRD and selected direction → page theme and connected HiFi target | `frontend-design` | `fd14eb2fcb59fde11d9e75501995f1a08f21beaedf0ec407c4d44a954dd0eef3` |
| design_compilation | frozen design-system pair | `design-system-compiler` | `3527edfb90b9562217aef9ae92b225044fa8cb9ebef57cc71e221eb77f81ba94` |
| frontend_implementation | implementation missions | `frontend-design` | `fd14eb2fcb59fde11d9e75501995f1a08f21beaedf0ec407c4d44a954dd0eef3` |
| ui_quality_verification | authorized HiFi review / consolidated UI acceptance | `impeccable` | `97f6246cccf374eb70b50b6b759e97a2a56b4bf8937489a259b32da5a161c7b7` |
| code_security_verification | fresh unified code-security review before final regression and closeout | `delivery-harness/references/security-review.md` | `efc4e497d10a77433d4088426d71e7165ef105f7b725867e907e2d0895793b79` |

All six slots were resolved on 2026-11-05 with the owner-approved installed-skill defaults; the seed instructions below are retained for future re-binds. Before managed work, observe the installed skill trees, show the exact choices and side effects to the owner, then replace each required stage slot with one skill name and its full-tree SHA-256. The `code_security_verification` slot is the exception: it binds `delivery-harness/references/security-review.md` with the SHA-256 of that file, not a separate skill. `pending` in both cells is allowed only outside the checked stage. Product Definition uses `--stage product-definition`; UI authoring uses `--stage ui-design`; compilation uses `--stage design-compilation`; a proven headless/backend-only scope uses `--stage backend`. Omit `--stage` for full UI delivery or unknown applicability. Recheck at every stage change; a stage result never authorizes a later stage. `frontend-design` is external and supports visual direction/frontend authoring only; do not claim compilation, conformance, or read-only modes it does not define. The pinned `impeccable` profile needs separate authorization for its side effects (`delivery-harness/references/verification-gates.md`); it is not a Harness read-only reviewer. `delivery-harness/scripts/check_skill_bindings.py` rejects unresolved, fenced, duplicate, malformed, missing, or drifted bindings. The security reviewer dispatched through `code_security_verification` receives no implementation or lifecycle authority.

## Deployment

No deployment configuration is established by this context refresh. Read the current project configuration and applicable deployment contract before any deployment. Verify separate preview and production resources and exact deployed identity. This record grants no external action.


## Mandatory Governance Routes

These routes apply only within an explicitly requested skill workflow. Ordinary tasks do not run them.

Resolve `delivery-harness/` references against the observed installed delivery-harness skill root, not a presumed target-local `skills/` directory. Read the complete named section before the action named by its trigger. The route is mandatory; an owner file's rules cannot be widened by this entry.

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
| Branch, commit, integration, archive, publication, cleanup, or protected-branch landing | `delivery-harness/references/governance/managed-delivery.md#git-safety` and `delivery-harness/references/commit-convention.md` |
| Managed PLAN/RUN | `delivery-harness/SKILL.md`, `delivery-harness/references/governance/managed-delivery.md#managed-product-delivery-harness-runs`, and `delivery-harness/references/project-operating-rules.md#managed-product-delivery-harness-runs` |
| Deployment model, verification, or platform move | `delivery-harness/references/deployment-contract.md#deployment-contract` |
| External setup and measurement sources | `delivery-harness/references/project-operating-rules.md#external-setup` |
| Review or acceptance claim | `delivery-harness/references/governance/managed-delivery.md#review-guidelines` |

The Epic and index record observed work; neither record grants product approval, marks a test PASS without evidence, or authorizes a commit, branch, install, push, deployment, cleanup, publication, or external action.
