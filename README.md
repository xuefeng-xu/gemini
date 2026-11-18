# University of Warwick Poster Template

- A LaTeX beamerposter theme adapted from [gemini](https://github.com/anishathalye/gemini).
- Uses the University of Warwick's [official colours](https://brand.warwick.ac.uk/en/brand-guidelines/design-elements/).
- Provides both landscape and portrait templates.

## Dependencies

### Overleaf

- [Click to create a new project on Overleaf](https://www.overleaf.com/docs?snip_uri=https://github.com/xuefeng-xu/gemini/archive/refs/heads/warwick.zip&engine=lualatex)

### Build locally

- Select `LuaLaTeX` as the compiler.
- To use `Makefile`, `latexmk` is needed.

## Usage

### Landscape

Use [poster-landscape.tex](poster-landscape.tex), or run `make landscape`

<p align="center">
<a href="https://raw.githubusercontent.com/xuefeng-xu/gemini/assets/warwick/poster-landscape.pdf">
<img src="https://raw.githubusercontent.com/xuefeng-xu/gemini/assets/warwick/poster-landscape.png">
</a>
</p>

### Portrait

Use [poster-portrait.tex](poster-portrait.tex), or run `make portrait`

<p align="center">
<a href="https://raw.githubusercontent.com/xuefeng-xu/gemini/assets/warwick/poster-portrait.pdf">
<img src="https://raw.githubusercontent.com/xuefeng-xu/gemini/assets/warwick/poster-portrait.png">
</a>
</p>

## Differences from gemini

- Set font size to `\LARGE` for better readability.
- Tightened spacing to fit more content.

## Acknowledgement

This project is build on [gemini](https://github.com/anishathalye/gemini).

## License

[MIT License](LICENSE.md)
