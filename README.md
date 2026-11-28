# spinner.fscss

A tiny FSCSS spinner library by [Omonire](https://github.com/omonire).

## File

- `spinner.fscss`

## Use

```fscss
@import((*) from "spinner.fscss")

/* Default spinner */
@spinner(.spinner)

/* Custom spinner */
@spinner(.loading, 48px, 5px, #16a34a, #dcfce7, .7s)
```

```html
<div class="spinner"></div>
```

## Build

```bash
fscss input.fscss output.css
```

Or with the Python wrapper:

```bash
python -m pip install fscss
python -c "import fscss; fscss.compile_file('input.fscss', 'output.css')"
```
