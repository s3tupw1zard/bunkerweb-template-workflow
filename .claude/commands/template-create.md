---
description: Create a new BunkerWeb template and initialize the app analysis workspace
---

Create a new BunkerWeb template workspace for the app identified by `$ARGUMENTS`.

## Argument parsing
- Treat the first token in `$ARGUMENTS` as the app slug.
- Treat any remaining text as optional extra instruction context.
- Never include extra instruction context in folder names, template names, or file names.
- If the app slug is missing or ambiguous, ask a clarifying question before proceeding.

## Task
Use `$ARGUMENTS` as the app slug unless the repository or upstream naming clearly requires a different slug.
Derive a human-readable app name when possible. If ambiguous, ask.

## Goals
1. Inspect similar existing templates first.
2. Create a conservative initial template for this app.
3. Initialize a structured app analysis workspace.
4. Use boilerplate files as the target pattern for all analysis documents.
5. Do not guess broad ModSecurity or CRS exclusions.

## Required workspace
Create these directories if missing:
- `analysis/apps/$ARGUMENTS/context/`
- `analysis/apps/$ARGUMENTS/logs/active/`
- `analysis/apps/$ARGUMENTS/logs/archive/`
- `analysis/apps/$ARGUMENTS/findings/`
- `analysis/apps/$ARGUMENTS/proposals/`

Create or update these files by following the matching boilerplates in `analysis/boilerplates/`:
- `analysis/apps/$ARGUMENTS/context/notes.md`
- `analysis/apps/$ARGUMENTS/context/known-legit-flows.md`
- `analysis/apps/$ARGUMENTS/context/environment.md`
- `analysis/apps/$ARGUMENTS/findings/false-positives.md`
- `analysis/apps/$ARGUMENTS/proposals/modsec-proposal.md`

Create or prepare these repository files if needed:
- `templates/$ARGUMENTS/template.json`
- `templates/$ARGUMENTS/README.md`
- `templates/$ARGUMENTS/configs/modsec/$ARGUMENTS_false_positives.conf`

## Rules
- Treat `analysis/boilerplates/*.md` as the required structural template.
- Preserve headings and overall shape from the boilerplates.
- Fill known facts from repository context, available documentation, and inspected files.
- Do not invent facts. Mark unknown details as `unknown`, an assumption, or an open question.
- Keep all repository-facing content in English.
- Ask targeted questions when the app behavior, deployment mode, or expected flows are unclear.
- Use the minimal-change principle for all security-related template work.

## Output
Use this structure:
1. Scope
2. Assumptions
3. Files created or updated
4. Security impact
5. Validation steps
6. Open questions

## Validation
If files are created or modified, run relevant validation commands when possible:
- `pre-commit run --all-files`
- `jq . templates/$ARGUMENTS/template.json`
- `nginx -t -c <config>` when meaningful

If validation cannot fully run, explain exactly why.