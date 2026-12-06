Fixes for Prompt Library.

- Paste works on a stock Noctalia configuration: "Follow Noctalia" now treats
  the default `auto` auto-paste mode as Ctrl+Shift+V.
- Prompts the plugin cannot read, such as hand-edited ones without a title, are
  kept in the file instead of being removed by the next save.
- Saves write to a unique temporary file, so they never overwrite an existing
  `prompts.json.tmp`.
- The README notes that paste goes to whichever window has focus.

Requires Noctalia plugin API 33+. Paste needs `wtype` and a compositor with the
Wayland virtual keyboard protocol; otherwise prompts are copied.
