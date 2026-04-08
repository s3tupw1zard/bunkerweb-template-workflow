# How to use

Creates template + analysis workspace in a fixed pattern:

```
/template-create vaultwarden
```

It only evaluates logs/active/ and updates false-positives.md and, if there is enough evidence, modsec-proposal.md.

```
/fp-analyze vaultwarden
```

Synchronizes template, findings, and proposal based on the current status.

```
/template-optimize vaultwarden
```
