---
description: Optimize an existing BunkerWeb template and keep the app analysis workspace in sync
---

Optimize the existing BunkerWeb template for the app identified by `$ARGUMENTS`.

## Argument parsing
- Treat the first token in `$ARGUMENTS` as the app slug.
- Treat any remaining text as optional extra instruction context.
- Never include extra instruction context in folder names, template names, or file names.
- If the app slug is missing or ambiguous, ask a clarifying question before proceeding.

## Scope
Use `$ARGUMENTS` as the target app slug and work only within:
- `templates/$ARGUMENTS/`
- `analysis/apps/$ARGUMENTS/`

## Goals
1. Inspect the existing template first.
2. Review the current context, findings, proposals, and active logs.
3. Improve or tighten the template in repository style.
4. Keep the app analysis files synchronized with current findings.
5. Prefer narrowing, simplifying, or better documenting current behavior over adding new broad exceptions.

## Inputs to inspect
Prioritize these files if they exist:
- `analysis/boilerplates/notes.md`
- `analysis/boilerplates/known-legit-flows.md`
- `analysis/boilerplates/environment.md`
- `analysis/boilerplates/false-positives.md`
- `analysis/boilerplates/modsec-proposal.md`
- `templates/$ARGUMENTS/template.json`
- `templates/$ARGUMENTS/README.md`
- `templates/$ARGUMENTS/configs/modsec/$ARGUMENTS_false_positives.conf`
- `analysis/apps/$ARGUMENTS/context/notes.md`
- `analysis/apps/$ARGUMENTS/context/known-legit-flows.md`
- `analysis/apps/$ARGUMENTS/context/environment.md`
- `analysis/apps/$ARGUMENTS/findings/false-positives.md`
- `analysis/apps/$ARGUMENTS/proposals/modsec-proposal.md`
- `analysis/apps/$ARGUMENTS/logs/active/`

Ignore archived logs unless I explicitly ask for historical comparison.

## Rules
- Keep app analysis files aligned with the boilerplate structure.
- Update findings and proposal files when the current evidence changes.
- Do not archive active logs automatically unless I explicitly instruct it.
- You may suggest moving analyzed logs to `logs/archive/` when a newer active log set supersedes them.
- Do not invent factual application behavior.
- Keep unknown details marked clearly as `unknown`, an assumption, or an open question.
- Keep all repository-facing content in English.
- Use the minimal-change principle.
- Do not add broad exclusions, blanket allow rules, or insecure whitelists unless explicitly requested.
- Keep analysis files synchronized with current findings.
- Do not archive active logs automatically unless explicitly instructed.
- Suggest archival only when the current active log set has been superseded by newer captures.

## Output
Use this structure:
1. Scope
2. Assumptions
3. Files to change
4. Current issues identified
5. Proposed improvements
6. Security impact
7. Validation steps
8. Open questions

## Validation
If files are created or modified, run relevant validation commands when possible:
- `pre-commit run --all-files`
- `jq . templates/$ARGUMENTS/template.json`
- `nginx -t -c <config>` when meaningful

If validation cannot fully run, explain exactly why.