# Release notes template

Used for every release of the Cinevia repositories. English first, then German. Keep it short: what changes for
the person at home, then details. Title: `Cinevia <version>` (server), `Cinevia <version> for Apple devices`
(apps), `cinevia-setup <version>`.

```markdown
**Highlights**

- One line per change a user notices, starting with the effect ("Blu-ray menus now …").

**Install or update**

- New: [quick start](https://github.com/cinevia-app/cinevia#quick-start) ·
  Update: `sudo apt upgrade cinevia-server` or `sudo bash install.sh` again (keeps your data) ·
  Docker: `ghcr.io/cinevia-app/cinevia-server:<version>`
- Check the download: `sha256sum --ignore-missing -c SHA256SUMS`

**Fixed**

- …

**For developers and assistants**

- Protocol / MCP changes (new tools, rights, message codes), with links.
- Breaking changes and what to do.

**Thanks** to … (contributors, bug reporters with permission)

---

**Deutsch**

- Das Wichtigste in zwei bis vier Zeilen, gleiche Reihenfolge wie oben.

Full changelog: <link to CHANGELOG.md or compare view>
```

Automatically generated notes are grouped by label (see `.github/release.yml` in each code repository):
`breaking`, `feature`, `fix`, `docs`, everything else under "Other changes".
