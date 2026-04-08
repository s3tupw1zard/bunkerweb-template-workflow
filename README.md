# bunkerweb-template-workflow

A structured analysis and development workflow for BunkerWeb templates using Claude Code slash commands.

## Quick overview

This repository provides a repeatable workflow for creating, analyzing, and optimizing BunkerWeb security templates. It is designed to be used inside a cloned `bunkerweb-templates` repository.

The workflow supports three main activities:
- **Template creation** - Generating initial templates for applications with a structured analysis workspace
- **False-positive analysis** - Reviewing ModSecurity logs to identify and document false positives
- **Template optimization** - Refining templates based on analysis findings

At its core, the workflow consists of:
1. An **analysis workspace** (`analysis/apps/<app>/`) that holds context, findings, and proposals
2. **Boilerplate markdown files** that enforce consistent structure across analysis documents
3. **Slash commands** (`.claude/commands/`) that drive the workflow from Claude Code

The analysis workspace and command files work together: commands read from and write to specific workspace paths, using boilerplate files as structural templates to ensure consistency.

## Repository structure

```
bunkerweb-template-workflow/
├── .claude/              # Claude Code configuration and slash commands
│   └── commands/         # Slash command definitions
├── analysis/             # Analysis workspace boilerplates and documentation
│   ├── README.md         # Analysis workspace quick reference
│   ├── boilerplates/     # Markdown templates for analysis files
│   └── apps/             # Per-app analysis directories (created by /template-create)
│       └── <app>/        # Individual app workspace
│           ├── context/      # Environment and flow documentation
│           ├── findings/     # Analysis results (false positives)
│           ├── logs/         # Active and archived logs
│           │   ├── active/   # Current logs being analyzed
│           │   └── archive/  # Processed log sets
│           └── proposals/    # ModSecurity exclusion proposals
├── CLAUDE.md             # BunkerWeb template authoring guidance (already included in the official repository)
├── CLAUDE.local.md       # Local customization notes
└── .gitignore.example    # Ignore entries for safe integration
```

### Analysis workspace paths

| Path | Purpose |
|------|---------|
| `analysis/apps/<app>/context/` | Stores the application context: notes, known flows, and environment details |
| `analysis/apps/<app>/findings/` | Contains the false positives analysis report |
| `analysis/apps/<app>/logs/active/` | Directory for logs currently being analyzed |
| `analysis/apps/<app>/logs/archive/` | Stored log sets with stable naming after analysis |
| `analysis/apps/<app>/proposals/` | ModSecurity exclusion proposals ready for template integration |

### Boilerplate files

Each boilerplate in `analysis/boilerplates/` provides a consistent structure for a specific analysis phase:

| File | Purpose | When to use |
|------|---------|-------------|
| `environment.md` | Documents the deployment context: exposure model, trusted IPs, proxy chain, host routing, and security layers | Created by `/template-create`, updated when environment details are confirmed |
| `notes.md` | App metadata and summary: name, slug, version, documentation, deployment mode, and observed behaviors | Created by `/template-create`, used as reference throughout workflow |
| `known-legit-flows.md` | Lists legitimate application flows (auth, admin, user, API, upload, callback, realtime) that should work | Created by `/template-create`, updated when flows are verified from logs |
| `false-positives.md` | Records false-positive findings with confidence levels, endpoint details, and rule IDs | Updated by `/fp-analyze` with findings from active logs |
| `modsec-proposal.md` | Contains proposed ModSecurity exclusions with rationale and security tradeoffs | Updated by `/fp-analyze` when high-confidence findings justify exclusions |

## Slash commands reference

All commands are invoked from within Claude Code and follow a consistent argument format.

### Argument format

All commands use the same argument pattern:
- **First token** = app slug (lowercase, no spaces, used for file/folder names)
- **Remaining text** = optional extra instruction context (ignored for naming, used as guidance)

Example: `/template-create myapp :: use nginx as the reverse proxy pattern`

### `/template-create`

Creates a new BunkerWeb template and initializes the app analysis workspace.

**Usage:**
```
/template-create app-name :: optional extra instruction
```

**Purpose:** Initialize a new template project with all required analysis files.

**When to use:** Start of the workflow for a new app that doesn't yet have a BunkerWeb template.

**Reads:** Repository context, similar existing templates, documentation in MCP index.

**Creates/updates:**
- `templates/<app>/template.json`
- `templates/<app>/README.md`
- `templates/<app>/configs/modsec/<app>_false_positives.conf`
- `analysis/apps/<app>/context/notes.md`
- `analysis/apps/<app>/context/known-legit-flows.md`
- `analysis/apps/<app>/context/environment.md`
- `analysis/apps/<app>/findings/false-positives.md`
- `analysis/apps/<app>/proposals/modsec-proposal.md`

### `/fp-analyze`

Analyzes active logs to identify ModSecurity or CRS false positives.

**Usage:**
```
/fp-analyze app-name :: optional extra instruction
```

**Purpose:** Review logs in `logs/active/` and document false positives with proposed fixes.

**When to use:** After copying logs to `analysis/apps/<app>/logs/active/` and before template optimization.

**Reads:**
- `analysis/boilerplates/false-positives.md`
- `analysis/boilerplates/modsec-proposal.md`
- `analysis/apps/<app>/context/notes.md`, `known-legit-flows.md`, `environment.md`
- `analysis/apps/<app>/logs/active/`

**Creates/updates:**
- `analysis/apps/<app>/findings/false-positives.md` (analysis results)
- `analysis/apps/<app>/proposals/modsec-proposal.md` (if confidence is high)

**Confidence rules:** Findings are marked high-confidence only when supported by repeated patterns, trusted IPs, expected flows, or corroborating context.

### `/template-optimize`

Optimizes an existing BunkerWeb template using current analysis findings.

**Usage:**
```
/template-optimize app-name :: optional extra instruction
```

**Purpose:** Refine the template and keep the analysis workspace synchronized.

**When to use:** After false-positive analysis has identified necessary exclusions.

**Reads:**
- Existing `templates/<app>/` files
- All analysis workspace files under `analysis/apps/<app>/`
- Active logs in `logs/active/`

**Creates/updates:**
- `templates/<app>/template.json` (improved template)
- `templates/<app>/configs/modsec/<app>_false_positives.conf` (exclusions)
- Analysis files synchronized with current findings

**Rules:** Prefers narrowing or simplifying existing rules over adding broad exceptions.

### `/logs-archive`

Archives processed active logs using a stable naming scheme.

**Usage:**
```
/logs-archive app-name :: optional extra instruction
```

**Purpose:** Move analyzed logs from `logs/active/` to `logs/archive/` with timestamped naming.

**When to use:** After logs have been fully analyzed and the active log set is superseded by a newer capture.

**Reads:** Contents of `logs/active/` and relevant findings/proposals.

**Creates/updates:**
- Renamed files in `logs/archive/` using pattern: `YYYY-MM-DD-NNN-app-name-logtype.log`
- Updates to findings/proposals referencing archived sets (if useful)

**Naming scheme:** `YYYY-MM-DD-NNN-<app>-<logtype>.log` where logtype is `container`, `modsec-audit`, `bunkerweb`, `nginx-error`, or `nginx-access`.

## End-to-end workflow

A typical template development cycle follows this sequence:

1. **Create template and workspace**
   ```
   /template-create myapp
   ```
   This creates the initial template and all analysis directories/files.

2. **Collect and copy logs**
   Place ModSecurity audit logs, BunkerWeb logs, container logs, and any other relevant logs into `analysis/apps/myapp/logs/active/`.

3. **Analyze false positives**
   ```
   /fp-analyze myapp
   ```
   Review logs, identify false positives, update `false-positives.md`, and create exclusion proposals in `modsec-proposal.md` if confidence is high.

4. **Optimize the template**
   ```
   /template-optimize myapp
   ```
   The template is refined using the analysis findings. Exclusions are written to the ModSecurity false positives config file.

5. **Archive processed logs (optional)**
   ```
   /logs-archive myapp
   ```
   When a newer log capture is taken, archive the old analyzed logs using stable naming.

6. **Repeat as needed** - Continue the cycle: collect new logs → analyze → optimize until the template works reliably.

## Setup

### Integration into bunkerweb-templates

1. Copy the `.claude` and `analysis` directories from this repository into the root of your cloned `bunkerweb-templates` repository:

   ```bash
   cd /path/to/bunkerweb-templates
   # Copy .claude and analysis directories from this workflow repository
   ```

2. Append the contents of `.gitignore.example` to a local ignore file (e.g., `~/.gitignore-bunkerweb-templates`):

   ```bash
   cat /path/to/bunkerweb-template-workflow/.gitignore.example >> ~/.gitignore-bunkerweb-templates
   ```

3. Register the local ignore file with git for this repository only:

   ```bash
   cd /path/to/bunkerweb-templates
   git config --local core.excludesFile ~/.gitignore-bunkerweb-templates
   ```

   This keeps the ignore rules local to this clone. For a global ignore instead, append the contents to `~/.config/git/ignore`.

### MCP configuration

Add the `mcp-local-rag` MCP server as `bunkerweb-rag`:

```bash
claude mcp add bunkerweb-rag --scope user \
  --env BASE_DIR=/path/to/your/bunkerweb/docs-folder \
  -- npx -y mcp-local-rag
```

Then ingest the documentation:

```
Ingest the whole folder /path/to/your/bunkerweb/docs-folder
```

### Local ignore entries

The `.gitignore.example` file contains entries for files and directories that should not be committed:

- `.claude/settings.local.json` - Local Claude settings
- `.claude/commands` - Command definitions (optional to exclude)
- `analysis/apps/` - Per-app analysis workspaces
- `analysis/boilerplates/` - Boilerplate templates (optional to exclude)
- `**/lancedb/` and `**/models/` - MCP-related local data

Using `git config --local core.excludesFile` keeps these rules local to your bunkerweb-templates clone and does not affect other repositories.
