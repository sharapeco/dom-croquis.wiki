## Supported

- All layout properties
- All positioning properties except for `z-index`
- `color`
- `background-color`
- `background-image` (limited supported, including `mix-blend-mode`)
- `border-style: solid`
- `border-radius`
- `box-shadow` (currently `<blur-radius>` does not work on Safari)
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
- `transform: scaleX, scaleY` on text (limited)
- `white-space`
- `z-index`

## Work in Progress

- Blur of `box-shadow` in Safari

## Not Supported

- `::before`, `::after` pseudo-elements
- Default appearance of form parts (`input[type=text]`, `input[type=search]`, `input[type=radio]`, `input[type=checkbox]`, `input[type=range]`, `textarea`, `select`, `button`, ...)
- Media controls (`<audio>`, `<video>`)
