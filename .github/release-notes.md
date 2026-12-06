Keyboard improvements for Prompt Library.

- Holding Up or Down keeps moving through the list, and the selection wraps
  from the last entry to the first.
- Tab steps through the selected row's buttons and then the header buttons.

Requires Noctalia plugin API 33+. Paste needs `wtype` and a compositor with the
Wayland virtual keyboard protocol; otherwise prompts are copied.
