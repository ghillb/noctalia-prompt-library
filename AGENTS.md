# Repository guidance

## Architecture

`prompt-library/` is the complete Noctalia plugin; there is no backend.

- `library.luau` owns the JSON library format, validation and the pure tree,
  flat and search transforms. Keep the panel free of storage logic.
- `paste.luau` owns copy and paste. Copy uses `noctalia.copyToClipboard`; paste
  copies first, closes the panel, then runs one detached `sh -c 'sleep; exec wtype'`
  helper. Never type prompt text with `wtype -- TEXT`: it breaks non-ASCII text and
  turns newlines into Enter presses.
- `view.luau` renders the library panel and holds per-open UI state.
- `editor_panel.luau` is a separate panel for the add/edit form (`editor.luau`).
  The library panel captures Up, Down and Shift+Enter for list navigation, and
  captured chords would break caret movement in the multiline prompt field. The
  library passes the prompt to edit through `noctalia.state` (`edit_request`);
  the editor re-reads the library before each write. The editor closes to the
  bar instead of reopening the library: a panel opened from plugin code cannot
  anchor to the bar icon, so the library would jump to its fallback position.

## Constraints

- Categories are limited to two levels: category and subcategory. A subcategory
  requires a category.
- Saving writes a temporary file and renames it. Never rewrite the user's library
  except through an explicit save or delete. A library that fails to load keeps
  the last valid prompts and shows the error.
- Paste stays optional. Hide it when `wtype` is missing, the compositor rejects the
  virtual keyboard probe, or the shortcut resolves to off. Copy always works.
- "Follow Noctalia" reads `shell.clipboard_auto_paste` through `noctalia.getSetting`.
- Use argv lists for subprocesses; pass dynamic values as arguments, never by
  interpolating them into a shell string.
- Keep `catalog.toml` identical to the manifest fields in `prompt-library/plugin.toml`.

## Validation

```sh
noctalia plugins lint prompt-library
```

CI also runs the community catalogue validator and checks version alignment.
Verify UI changes in the live panel: tree, flat and search views, keyboard
selection, the editor, and paste into a terminal and a browser text field.
Panels opened with exclusive keyboard focus capture typing, so coordinate live
tests with whoever uses the desktop.

## Public repository

- Never commit personal prompt libraries, local paths, usernames or identifying
  captures. Use neutral example prompts in screenshots.
- Host screenshots and clips externally and link them from the README.
- Keep `prompt-library/README.md` plain Markdown for the plugin catalogue and
  focused on requirements, usage, settings and removal.

## Git

Use conventional commit messages without agent attribution or added co-authors.
Commit when requested; do not push, tag, rewrite history or delete branches
without explicit authorization.
