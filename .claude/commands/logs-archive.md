---
description: Archive processed active logs for an app using a stable naming scheme
---

Archive the active logs for the app identified by `$ARGUMENTS`.

## Argument parsing
- Treat the first token in `$ARGUMENTS` as the app slug.
- Treat any remaining text as optional extra instruction context.
- Never include extra instruction context in folder names, template names, or file names.
- If the app slug is missing or ambiguous, ask a clarifying question before proceeding.

## Scope
Work only within:
- `analysis/apps/$ARGUMENTS/logs/active/`
- `analysis/apps/$ARGUMENTS/logs/archive/`
- `analysis/apps/$ARGUMENTS/findings/false-positives.md`
- `analysis/apps/$ARGUMENTS/proposals/modsec-proposal.md`

## Task
Move only the logs that have already been analyzed and approved for archival from `logs/active/` to `logs/archive/`.

## Naming scheme
Rename archived files to:

`YYYY-MM-DD-NNN-$ARGUMENTS-logtype.log`

Where:
- `YYYY-MM-DD` is the archival date
- `NNN` is a zero-padded sequence number
- `$ARGUMENTS` is the app slug
- `logtype` is a normalized type such as:
  - `container`
  - `modsec-audit`
  - `bunkerweb`
  - `nginx-error`
  - `nginx-access`

## Rules
- Do not archive logs automatically without explicit instruction or confirmation.
- Do not delete any logs.
- Preserve the original content exactly.
- If a file with the target name already exists, choose the next unused sequence number.
- After archival, update the relevant findings or proposal files to reference the archived log set if useful.
- Keep all repository-facing content in English.

## Output
Use this structure:
1. Scope
2. Assumptions
3. Files moved or renamed
4. Security impact
5. Validation steps
6. Open questions

## Validation
If files were moved or renamed, explain whether any follow-up validation is needed.