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

Create or update only these analysis files by following the matching boilerplates in `analysis/boilerplates/`:
- `analysis/apps/$ARGUMENTS/context/notes.md`
- `analysis/apps/$ARGUMENTS/context/known-legit-flows.md`
- `analysis/apps/$ARGUMENTS/context/environment.md`
- `analysis/apps/$ARGUMENTS/findings/false-positives.md`
- `analysis/apps/$ARGUMENTS/proposals/modsec-proposal.md`

When creating these analysis files:
- include only baseline app information, documented behavior, known reverse-proxy requirements, and clearly marked unknowns,
- do not pre-fill findings or proposals with guessed false positives, guessed exclusions, or speculative app-specific security rules.

Create or prepare only these repository files if needed:
- `templates/$ARGUMENTS/template.json`
- `templates/$ARGUMENTS/README.md`

Do not create `templates/$ARGUMENTS/configs/modsec/$ARGUMENTS_false_positives.conf` during template creation.
That file should only be created later, after `fp-analyze` or `template-optimize` has enough evidence from real logs or clearly documented application requirements.

## Rules
- Treat `analysis/boilerplates/*.md` as the required structural template.
- Preserve headings and overall shape from the boilerplates.
- Fill known facts from repository context, available documentation, and inspected files.
- Do not invent facts. Mark unknown details as `unknown`, an assumption, or an open question.
- Keep all repository-facing content in English.
- Ask targeted questions when the app behavior, deployment mode, or expected flows are unclear.
- Use the minimal-change principle for all security-related template work.
- Treat template creation as a baseline initialization step, not a tuning step.
- Do not infer false positives, ModSecurity exclusions, CRS exclusions, header relaxations, or app-specific allow rules from assumptions alone.
- If a future config surface is likely needed but the exact value is not yet known, prefer one of:
  - leave the related variable empty,
  - omit the variable for now,
  - or document it as an open question in the analysis workspace.
- Do not create placeholder ModSecurity exclusion files just to mirror other templates.
- Actual ModSecurity tuning starts only after real logs are placed into `analysis/apps/$ARGUMENTS/logs/active/`.

## ModSecurity config handling
- Do NOT create or populate `templates/$ARGUMENTS/configs/modsec/$ARGUMENTS_false_positives.conf` during template creation.
- Template creation happens before real ModSecurity audit logs are available, so no app-specific false-positive rules, CRS exclusions, or security relaxations should be created yet.
- ModSecurity configuration files should only be created or populated after:
  1. the basic template has been deployed,
  2. real logs have been collected and placed into `analysis/apps/$ARGUMENTS/logs/active/`,
  3. `fp-analyze` has identified concrete false positives, OR
  4. `template-optimize` has concrete evidence from logs or clearly documented app requirements.
- During template creation, only include ModSecurity-related settings in `template.json` when they are already known to be required at a high level.
- Do not create guessed exclusion rules, guessed CRS tuning, or app-specific bypasses before evidence exists.
- The analysis workspace should be prepared for later findings, but not pre-populated with speculative ModSecurity conclusions.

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

## Evidence-first configuration defaults
- Build only the minimum viable template for the app's known functionality and deployment pattern.
- Include settings only when they are:
  - required for core app functionality,
  - required for known reverse-proxy behavior,
  - required for documented WebSocket or upload behavior,
  - or clearly justified by existing repository patterns for the same app category.
- Do not pre-populate optional hardening or policy settings with guessed values.
- If a setting may be needed later but the required value is not yet known, prefer one of these approaches:
  - include the variable with an empty value, or
  - include a deliberately minimal baseline value,
  whichever is safer and less assumptive for that setting.
- Do not copy large header policies, permissions, or feature allowlists from unrelated templates.
- For settings such as `CONTENT_SECURITY_POLICY`, `PERMISSIONS_POLICY`, `REFERRER_POLICY`, `COOKIE_FLAGS`, and similar policy-style variables:
  - only set a concrete value during template creation when the requirement is clearly documented or already known,
  - otherwise leave the variable empty or at a minimal baseline that is unlikely to overconstrain the app.
- Treat TLS, DNS challenge details, custom certificate material, antibot modules, blacklist modules, DNSBL, and similar deployment-policy knobs as admin-controlled unless the app truly depends on them.
- Prefer a template that is incomplete but honest over a template filled with speculative defaults.
- For ModSecurity, CRS, and similar security tuning, prefer no app-specific config over speculative config during template creation.
- Real log evidence takes precedence over guessed compatibility assumptions.
- Any app-specific exclusions, allowlists, or relaxations must be deferred until the log analysis phase unless they are already clearly documented and well-established for that app.
