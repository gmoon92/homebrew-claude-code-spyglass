# homebrew-claude-code-spyglass

Homebrew tap for [**spyglass**](https://github.com/gmoon92/claude-spyglass) — local observability for Claude Code (token, cost, anomaly).

## Install

```bash
brew tap gmoon92/claude-code-spyglass
brew install spyglass
```

The bundled binary embeds the Bun runtime — **no system Bun required**.

## Usage

```bash
# Persistent (auto-start at login)
brew services start spyglass
spyglass open

# Or manual mode (current session only)
spyglass start
spyglass open

# Update
brew upgrade spyglass

# Uninstall
brew uninstall spyglass
rm -rf ~/.spyglass    # optional — wipe local data
```

Data lives in `~/.spyglass/`.

## Notes

- The formula installs a **standalone executable** (Bun-compiled). It is signed with **ad-hoc codesign** only — not an Apple Developer ID. `spctl` may report it as unsigned; this is expected for a CLI tool.
- Source: [gmoon92/claude-spyglass](https://github.com/gmoon92/claude-spyglass)
- Updates are delivered via `brew upgrade` (canonical channel).

---

> This tap is auto-updated by the release pipeline of the source repository on each tagged release.
