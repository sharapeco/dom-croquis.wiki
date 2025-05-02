## Supported

- All layout properties
- All positioning properties
- `color`
- `background-clip` except for `text`
- `background-color`
- `background-image` (very limited support)
- `border-style: solid`
- `border-radius`
- `box-shadow` (some color of blurred shadow is not accurate on Safari)
- `display`
- `font` (`font-style`, `font-variant`, `font-weight`, `font-size`, `font-family`)
- `font-kerning`
- `font-stretch`
- `font-variant-caps`
- `letter-spacing`
- `line-height`
- `mix-blend-mode`
- `opacity`
- `overflow: hidden`
- `text-align`
- `text-decoration: underline` (limited to elements that contain only text nodes)
- `transform: translateX, translateY`
- `transform: scaleX, scaleY` on text (limited support, for condensed/extended styling)
- `white-space`
- `z-index`

## Work in Progress

- 💭

## Currently Not Supported

- `background-clip: text`
- `linear-gradient()`, `conic-gradient()`, `radial-gradient()`
- `text-shadow`
- Inline SVG

## Never Supported

- `::before`, `::after` pseudo-elements
- Default appearance of form parts (`input[type=text]`, `input[type=search]`, `input[type=radio]`, `input[type=checkbox]`, `input[type=range]`, `textarea`, `select`, `button`, ...)
- Media controls (`<audio>`, `<video>`)
