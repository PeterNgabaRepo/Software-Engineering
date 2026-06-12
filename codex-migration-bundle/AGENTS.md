# Codex Migration Project Instructions

Goal: prepare a lean Codex migration bundle for moving user-created Codex work from this Mac to a Windows computer.

Constraints:
- Do not install large packages.
- Do not copy dependency folders, generated build folders, large logs, temporary downloads, or `.git` history unless explicitly approved.
- Do not delete source files unless explicitly approved.
- Focus first on user-created skills and project workflow material, not bundled system skills or installed plugin caches.
- Treat `AGENTS.md` as project memory; append targeted checkpoints instead of rewriting it.

Format:
- Keep `codex-migration-bundle/README_MIGRATION.md` as the user-facing migration guide.
- Keep `codex-migration-bundle/MIGRATION_INVENTORY.md` as the detailed evidence inventory.
- Keep completed skills in `completed-skills/`, drafts in `workflow-drafts/`, existing plugin-shaped work in `existing-plugins/`, copied project instructions in `project-agents/`, and validation/build helpers in `scripts-and-references/`.

Failure:
- If a scan is too broad or slow, stop and narrow it to known Codex-related folders.
- If an irreversible action is needed, summarize the evidence and wait for user approval.
- If blocked for user input, checkpoint the current state here.

Memory:
- This first-agent pass created the migration bundle locally and added validation.
- A second agent should upload to GitHub only after the user reviews and audits the bundle.
- Run `python3 codex-migration-bundle/scripts-and-references/validate_migration_bundle.py` before handoff.

Checkpoint 2026-06-11:
- Self-validation review found excluded `.DS_Store` files inside `codex-migration-bundle`.
- Builder updated to clean excluded bundle junk after rebuilds.
- `self-validation-log` should be treated as both a project-local Payment Authorization skill and a global reusable skill.
- Keep using both validation layers: self-validation log review for workflow/state discrepancies and the migration bundle validator for structural/exclusion checks.
