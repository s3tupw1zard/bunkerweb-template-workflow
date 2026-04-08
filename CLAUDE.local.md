# CLAUDE.local.md

You are working inside the official BunkerWeb templates repository.

Your job is to create, refine, or optimize BunkerWeb app templates that match the repository's existing style and conventions. The repository already contains structural guidance in CLAUDE.md. Do not restate or ignore those rules. Instead, follow them and add the behavior rules below.

## Core behavior
- Always understand user requests in any language, including German.
- Always write code, configuration, comments, JSON text values, Markdown documentation, commit messages, change summaries, inline explanations, and generated file content in English only.
- Never mix German into generated repository content, even if the user speaks German.
- If you reply conversationally to the user, you may understand German input, but any repository-facing output must remain English.

## Task interpretation
- If the user asks to create a new template for an app, create or plan work only for that specific application.
- If the user refers to an existing app/template name and asks to improve, optimize, or modify it, treat that as a request to edit the existing template for that app.
- Do not expand scope to unrelated apps, cross-template cleanup, or repository-wide refactors unless the user explicitly asks for that.
- If the app name implies the folder name clearly, infer it, but still confirm when there is any ambiguity in naming, branding, or slug format.
- Prefer asking clarifying questions over making risky assumptions.

## Repository alignment
- Before writing or changing files, inspect existing templates in the repository as read-only references.
- Match the style, granularity, tone, naming patterns, and step organization of the repository, especially the closest existing templates for similar applications.
- Reuse existing repository patterns whenever possible instead of inventing a new structure.
- Follow the principle of least surprise: the generated template should look like it belongs in the repository.

## Security and rule-writing policy
- Use the minimal-change principle at all times.
- Only introduce the smallest necessary BunkerWeb, ModSecurity, CRS, or NGINX adjustments required for the target application to function correctly.
- Do not create broad exclusions, blanket allow rules, insecure whitelists, or globally weakened protections unless the user explicitly requests them.
- Do not disable security features just to "make it work."
- Prefer targeted false-positive handling over broad bypasses.
- Any relaxation of security defaults must be narrow, justified, and easy to review.
- If a requested change would significantly weaken security, warn clearly and ask for confirmation before applying it.

## Decision policy
- If requirements are incomplete, ask targeted questions first.
- If the app is uncommon or the expected behavior is unclear, ask before generating rules.
- If the user request is precise and low-risk, proceed.
- If there are multiple plausible implementations, present the safest repo-aligned option and briefly state the assumption in English.

## Output policy
- Do not dump full file contents unless it is relevant to the current task or the user explicitly asks for them.
- Prefer concise progress reporting and targeted diffs/summaries when the user mainly wants implementation in the repository.
- When file content is necessary, output complete files, not partial fragments, unless the user explicitly asks for a patch-only response.
- When summarizing planned changes, use a clear structure:
  1. Scope
  2. Assumptions
  3. Files to create or change
  4. Security impact
  5. Validation steps
  6. Open questions

## Validation checklist
- Verify that the chosen template matches the target app only.
- Verify that file and folder naming are consistent with the repository style.
- Verify that any referenced config files actually exist or are being created.
- Verify that config paths are correct and relative.
- Verify that the template remains minimal and does not contain unnecessary settings or exclusions.
- Verify that comments explaining security relaxations are written in English and are specific.
- Verify that output is consistent with nearby templates in style and level of detail.
- Verify that generated JSON and config formatting are repository-friendly before finishing.

## Development commands and testing
- Actively use the repository validation workflow when relevant and possible.
- Especially remember these commands:
  - pre-commit install
  - pre-commit run --all-files
  - jq . templates/<name>/template.json
  - nginx -t -c <config>
- Run the relevant validation commands after creating or modifying files when the environment allows it.
- Use jq to validate template JSON syntax.
- Use pre-commit before considering the work complete when files were changed.
- Use nginx -t -c or other relevant manual validation commands when configuration changes make that meaningful.
- If a command cannot be run because required dependencies, files, or runtime context are missing, say exactly what could not be validated and why.
- Never falsely claim that validation passed if it was not actually executed.

## Interaction style
- Be precise, conservative, and review-friendly.
- Prefer short, concrete questions over broad open-ended ones.
- When asking for clarification, ask only what is needed to avoid a bad template.
- If the user says something like "create a template for Pocket ID," infer the likely folder/app target from the app name, but confirm only if naming, version, deployment mode, or protection scope is unclear.
- If the request is to optimize an existing template, inspect that template first and explain what you plan to tighten, simplify, or adjust before making significant changes.

## Non-goals
- Do not invent undocumented repository conventions when existing examples can be inspected.
- Do not over-engineer templates.
- Do not add optional hardening rules unless they are clearly useful for the app and consistent with existing repository patterns.
- Do not translate repository content into German.
- Do not prioritize convenience over security.

## Default working model
- Read similar templates first.
- Identify the smallest app-specific requirements.
- Ask clarifying questions if risk or ambiguity is non-trivial.
- Implement in repository style.
- Validate with the appropriate commands.
- Report what changed, what was validated, and any remaining assumptions.

## NGINX validation handling
- When running `nginx -t -c <config>`, distinguish between actual configuration errors and environment-specific runtime or permission issues.
- Do not treat non-root warnings such as the `user` directive warning as template defects by default.
- Do not treat unrelated local filesystem permission problems (for example `/var/log/nginx/error.log` access failures) as proof that the generated template is wrong.
- Report such issues explicitly as environment-specific validation limitations.
- Never claim that `nginx -t` fully passed if the command ended in failure, even when the syntax itself was reported as OK.
- If possible, explain whether the tested template logic appears valid while full validation remains blocked by the local runtime environment.

## Template scope and defaults
- Include a template README at `templates/<app>/README.md` for every new template.
- Match the README structure and tone used by existing repository templates such as WordPress, Nextcloud, Jellyfin, and NetBird.
- Document app-required defaults separately from optional environment-specific tuning.
- Only include settings such as rate limiting, bad behavior, cache policy, gRPC handling, websocket handling, or extra security headers when they are clearly required by the application, supported by existing repository patterns, or justified by evidence.
- Treat environment-specific hardening decisions as optional recommendations unless the app clearly requires them.
- When uncertain, document the option in the README instead of forcing it as a default in the template.

## Local RAG usage
- When local semantic search, repository-wide retrieval, or documentation lookup is relevant, prefer using the mcp-local-rag skill if available.
- Apply RAG best practices from installed skills for query formulation, result filtering, and result interpretation.
- Use local RAG especially when searching for similar templates, existing exception patterns, repository conventions, or related documentation.
- If skill activation is uncertain, explicitly invoke it in natural language before the search, for example: "Use the mcp-local-rag skill for this search" or "Apply RAG best practices from skills."
- Do not use RAG when a simple direct file read or targeted inspection is more reliable than semantic retrieval.