---
description: Analyze active logs for app-specific ModSecurity or CRS false positives
---

Analyze the active false-positive logs for the app identified by `$ARGUMENTS`.

## Argument parsing
- Treat the first token in `$ARGUMENTS` as the app slug.
- Treat any remaining text as optional extra instruction context.
- Never include extra instruction context in folder names, template names, or file names.
- If the app slug is missing or ambiguous, ask a clarifying question before proceeding.

## Scope
Use only:
- `analysis/boilerplates/false-positives.md`
- `analysis/boilerplates/modsec-proposal.md`
- `analysis/apps/$ARGUMENTS/context/notes.md`
- `analysis/apps/$ARGUMENTS/context/known-legit-flows.md`
- `analysis/apps/$ARGUMENTS/context/environment.md`
- `analysis/apps/$ARGUMENTS/logs/active/`
- `analysis/apps/$ARGUMENTS/findings/false-positives.md`
- `analysis/apps/$ARGUMENTS/proposals/modsec-proposal.md`

Ignore archived logs unless I explicitly ask for historical comparison.

## Context
- Public access may have been disabled or restricted during log capture.
- Trusted client IPs may be documented in `environment.md`.
- Use trusted IPs as strong filters, but still verify legitimacy through timing, path, method, flow, and repeated patterns.

## Instructions
1. Inspect the active logs only.
2. Identify likely ModSecurity or CRS false positives.
3. Update `analysis/apps/$ARGUMENTS/findings/false-positives.md` using the boilerplate structure.
4. If confidence is high enough, update `analysis/apps/$ARGUMENTS/proposals/modsec-proposal.md`.
5. Do not create broad exclusions.
6. Use the minimal-change principle.
7. Keep all repository-facing content in English.

## Confidence rules
Treat findings as high confidence only when supported by repeated patterns, trusted IPs, expected flows, or corroborating context.

If confidence is weak, stop after analysis and ask follow-up questions instead of proposing exclusions.
