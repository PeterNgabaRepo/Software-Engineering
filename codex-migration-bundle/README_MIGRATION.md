# Codex Migration Bundle

This bundle collects user-created Codex work from the Mac at `/Users/peterngaba` for review before moving it to a Windows computer.

## What Was Copied

- Completed user-made global skills from `.codex/skills`.
- Project-local skills from Payment Authorization, Patents, Turo, and the `Codex 2` backup folder.
- Project `AGENTS.md` files with path context under `project-agents/`.
- The Payment Authorization workspace under `workflow-drafts/payment-gateway-workspace/`.
- Small workflow planning and handoff documents under `workflow-drafts/`.
- One existing plugin-looking staging bundle under `existing-plugins/`, excluding dependency/build/cache junk.
- Validation and build scripts under `scripts-and-references/`.

## What Was Not Copied

- `node_modules`, `.venv`, `venv`, `__pycache__`, `.git`, `dist`, `build`, `.cache`, `.DS_Store`.
- Large or noisy generated files such as logs and Python bytecode.
- Bundled/system Codex skills and installed plugin cache folders that can be reinstalled.
- Temporary downloads and generated artifacts that can be recreated.

## What To Reinstall On Windows

- Codex or the current OpenAI/Codex desktop or CLI environment.
- Python 3.12+ if you plan to run the Payment Authorization scripts.
- Node.js only for workflows that include JavaScript tools.
- Any package dependencies listed in `MIGRATION_INVENTORY.md`; install them fresh instead of copying dependency folders.

## WSL Recommendation

WSL is recommended. These workflows contain Mac and Unix-style paths, shell habits, and Python scripts. WSL will make the migration smoother than native PowerShell-only execution.

## Skills That Seem Complete

- `agentic-failure-escalation`
- `airbnb-message`
- `authorization-gateway-blocker`
- `doordash-checkout`
- `self-validation-log`
- `turo-toll-reimbursement`
- `patent-nonfinal-downloader`

## Draft Workflows

- Payment gateway / authorization gateway / VCC consumer work is preserved under `workflow-drafts/payment-gateway-workspace/`.
- Turo Google Sheets remote workflow and Codex handoff notes are preserved under `workflow-drafts/`.
- Plugin-looking staging work is preserved as-is under `existing-plugins/`; do not treat it as a completed installed plugin until reviewed.

## What To Test First On Windows

1. Open each copied `SKILL.md` and confirm Codex recognizes the skill structure.
2. Run `python scripts-and-references/validate_migration_bundle.py` from the bundle root.
3. Test the Payment Authorization validator after reinstalling Python dependencies, if any are required.
4. Test one browser workflow skill manually before automating or converting anything into a plugin.
5. After audit, a second agent can upload this bundle to GitHub.
