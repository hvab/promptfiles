# promptfiles

Repository for storing AI instructions and their [change history](CHANGELOG.md).

Symlinks to the file from this repo (run from the repository root):

```bash
ln -s "$(pwd)/AGENTS.md" ~/.codex/AGENTS.md
ln -s "$(pwd)/AGENTS.md" ~/.claude/CLAUDE.md
```

Fallback: if you want one file for both tools, it's easiest to keep `CLAUDE.md` and add it to the fallback in Codex:

```toml
# ~/.codex/config.toml
project_doc_fallback_filenames = ["AGENTS.md", "CLAUDE.md"]
```
