Safer paste and library saves for Prompt Library.

- Paste is now off by default, and prompts are copied. Turn it on by choosing a
  paste shortcut, or Follow Noctalia, in the plugin settings. If you used paste
  before, set `paste_shortcut` again after updating.
- Saves keep fields and records the plugin does not use, and other top-level
  keys in the library file.
- A library file with `null` values or empty lists is no longer saved over,
  because Noctalia's JSON support cannot write those back unchanged.
- The README asks you to keep the library file in a folder only you can write to.

Requires Noctalia plugin API 33+. Paste needs `wtype` and a compositor with the
Wayland virtual keyboard protocol; otherwise prompts are copied.
