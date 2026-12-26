# emergent-prompt-builder

Workflow skill for the current Emergent platform.

The legacy edition described a fixed five-agent team, a fixed MongoDB stack for every project, no more than four prompts per phase and a two-attempt stop rule. The new version selects the current agent according to the job, plans in manageable slices, measures convergence by new evidence, uses GitHub/forking/savepoints and separates agent output from independent verification.

## What is new in 2026.12.26

- Added the autonomous E3 agent and Maxx mode; E1.5 and Prototype left the recommended choices.
- The agent is fixed for the life of a job; Plan mode does not exist in E3, and the skill says how to work around it.
- Updates are now scripted (`scripts/skill_update.py`): cached check, consented update and rollback, pinned origin and integrity manifest.

## Updating

```bash
python3 scripts/skill_update.py check                      # read-only
python3 scripts/skill_update.py apply --version X --yes    # after you approve
python3 scripts/skill_update.py rollback --yes             # undo (copied installs)
```

Copies older than this version need one last manual update (`git pull` or a fresh download),
because the script did not exist in them. Details in
[references/version-check.md](references/version-check.md).

## Core sequence

```text
inspect -> choose agent/autonomy -> contract -> phase -> evidence checkpoint -> verify -> approved release
```

## Verification

```bash
python3 scripts/validate_skill.py
```
