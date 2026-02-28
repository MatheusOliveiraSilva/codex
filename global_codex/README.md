# Portable Global Codex Setup

This folder is a versionable copy of the portable part of the `~/.codex` setup from this Mac.

It includes:

- `AGENTS.md`
- `config.toml`
- `agents/`
- `skills/` relevant to the global workflow

It does not include:

- `auth.json`
- caches
- sqlite
- snapshots
- app-generated state
- built-in system files that do not belong to your authored setup

## How To Apply It On Another Mac

```bash
mkdir -p ~/.codex ~/.codex/agents ~/.codex/skills
cp global_codex/AGENTS.md ~/.codex/AGENTS.md
cp global_codex/config.toml ~/.codex/config.toml
cp -R global_codex/agents/. ~/.codex/agents/
cp -R global_codex/skills/. ~/.codex/skills/
```

After that, restart Codex and adjust local MCPs and credentials as needed.
