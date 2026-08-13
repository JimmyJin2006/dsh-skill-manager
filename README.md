# dsh-skill-manager

A skill manager for the DeepSeek Harness (dsh) Web GUI: browse every installed
skill right inside Settings — a top-level **Skills** entry in the sidebar that
you can move into the Plugins section with one click.

## Features

- **Settings → Skills** (top-level, default): a read-only catalog of every
  skill the session can load, scanned from your user skill roots
  (`$DSH_HOME/skills`, `~/.agents/skills`).
- Each card shows the skill name, an invocation badge (**Model + user** /
  **User-only** / **Model-only**), and its description; expand it to see the
  source root and file path.
- Search filters by name and description.
- **Move the entry with one button**: "Move to the Plugins tab" removes the
  Skills entry from the sidebar and re-creates it as a tab inside
  Settings → Plugins; "Move back to the sidebar" reverses it. The choice is
  persisted in `localStorage` — exactly one entry exists at any time.
- Read-only: this plugin never writes or modifies skill files.

## Installation

```bash
dsh plugin --profile web add dsh-skill-manager
```

Or from a local checkout:

```bash
dsh plugin --profile web add /absolute/path/to/dsh-skill-manager
```

If your profile already lists the package as a dependency (e.g. you installed
it with `dsh plugin add`), you only need the insert row in
`~/.dsh/profiles/web/cordis.patch.yml` (the config watcher hot-reloads it,
no restart required):

```yaml
- insert:
    - id: ui-skill-manager
      name: dsh-skill-manager
```

> Do **not** keep the same plugin both in `dsh.profile.bundles` and in a
> patch insert row — that mounts it twice.

## Structure

- `lib/index.js` — host half: scans skill roots, parses `SKILL.md`
  frontmatter, serves the catalog at `GET /api/skill-manager/list`
  (same-origin fenced).
- `lib/client.js` — browser half: registers the `settings.section` entry
  (sidebar, order 12) and the `settings.plugins.tab` entry, and moves between
  them at runtime through `ctx.slots.register` disposers.
- `cordis.patch.yml` — the bundle patch that inserts the `ui-skill-manager`
  row.

## License

MIT
