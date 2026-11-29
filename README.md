# spinner.fscss

> Tiny FSCSS spinner micro-library — shared loading helpers for FSCSS modules.

**Requires FSCSS ≥ 1.2.6**

Helper | Role
---|---
`spinner-keyframes` | Adds the `spinner-turn` animation
`spinner-base` | Creates spinner styles for a selector
`spinner` | Main helper: keyframes + spinner styles

## Install / import

Registry name (when published in FSCSS module space):

```fscss
@import((spinner) from fscss:spinner)
@import((*) from fscss:spinner)
```

Local:

```fscss
@import((*) from "./spinner.fscss")
```

## Use

```fscss
@import((*) from "./spinner.fscss")

/* Default spinner */
@spinner(.spinner)

/* Custom spinner */
@spinner(.loading, 48px, 5px, #16a34a, #dcfce7, .7s)
```

```html
<div class="spinner" aria-label="Loading"></div>
```

## Helpers

### `spinner(sel, size, border, color, track, speed)`

- `sel`: selector, default `.spinner`
- `size`: width/height, default `40px`
- `border`: border thickness, default `4px`
- `color`: active top color, default `#2563eb`
- `track`: ring color, default `#e5e7eb`
- `speed`: animation duration, default `.8s`

### `spinner-keyframes()`

Use once if you want to output only keyframes.

### `spinner-base(...)`

Use when keyframes are already present.

## Build

```bash
fscss input.fscss output.css
```

Or with the Python wrapper:

```bash
python -m pip install fscss
python -c "import fscss; fscss.compile_file('input.fscss', 'output.css')"
```

## License

MIT
