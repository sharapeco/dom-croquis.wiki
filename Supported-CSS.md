## Supported

- All layout properties
- All positioning properties
- `color`
- `background-clip` except for `text`
- `background-color`
- `background-image`
  - `url(...)` (very limited support)
- `border` (only `border-style: solid`)
- `border-radius`
- `box-shadow`
- `display`
- `font` (`font-style`, `font-variant`, `font-weight`, `font-size`, `font-family`)
- `font-kerning`
- `font-stretch`
- `font-variant-caps`
- `letter-spacing` (Safari 18.4+)
- `line-break`
- `line-height`
- `mix-blend-mode`
- `opacity`
- `overflow: hidden`
- `text-align`
- `text-decoration: underline` (limited to elements that contain only text nodes)
- `text-shadow`
- `transform: translateX, translateY`
- `transform: scaleX, scaleY` on text (limited support, for condensed/extended styling)
- `visibility`
- `white-space`
- `word-break`
- `word-spacing` (except for negative value)
- `z-index`

## Work in Progress

- `background-image:` `linear-gradient()`, `conic-gradient()`, `radial-gradient()`

## Currently Not Supported

- `background-clip: text`
- `border-image`
- `border-style: dashed`, `dotted`, `double` – will be limited support
- `object-fit`
- Inline SVG

## Never Supported

- `box-decoration-break` — due to complex calculation of row size
- `content` and `::before`, `::after` pseudo-elements — due to complexity of CSS parsing
- `list-style` — create markers manually with grid layout instead
  - `list-style-image`
  - `list-style-position`
  - `list-style-type`
- `outline` — due to rendering differences between browsers
- `zoom`
- `-webkit-text-stroke`
- Default appearance of form parts (`input[type=text]`, `input[type=search]`, `input[type=radio]`, `input[type=checkbox]`, `input[type=range]`, `textarea`, `select`, `button`, ...)
- Media controls (`<audio>`, `<video>`)
