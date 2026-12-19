# Ahmed Achour – CV / Lebenslauf

LaTeX sources for Ahmed Achour's one-page CV, in German and English.

| File | Language | PDF |
|------|----------|-----|
| `lebenslauf_de.tex` | Deutsch | `lebenslauf_de.pdf` |
| `cv_en.tex` | English | `cv_en.pdf` |

`foto_rund.jpg` is the profile photo; it is clipped to a circle in the header.

Portfolio: https://ahmedachour000.github.io/portfolio/

## Build

The CVs are compiled with [Tectonic](https://tectonic-typesetting.github.io/), which downloads the LaTeX packages it needs on first run:

```bash
tectonic lebenslauf_de.tex
tectonic cv_en.tex
```

Requirements: the `lmroman10` (Latin Modern) OpenType fonts and the `fontawesome` package, both fetched by Tectonic automatically. Any XeLaTeX/LuaLaTeX setup with `fontspec` works too.

To build without the photo, change `\fototrue` to `\fotofalse` near the top of each file.
