# v1.1.0

Overlays can now be styled:

- The overlay's colours, fonts and sizes come from `--show-code-*` CSS custom properties, which you can set in your own CSS.
- The `show-code` document option takes a `class` and a `style`, applied to every overlay in the deck.
- `show-code-class` and `show-code-style` attributes on a marked heading or div style just that overlay.
- A built-in `light` style: `show-code-class="light"`.

Fixed: long lines in the overlay now wrap as intended. Quarto's theme styles for `code` were overriding the overlay's own.

# v1.0.0

Initial release
