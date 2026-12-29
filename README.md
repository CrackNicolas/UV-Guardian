# UV-Guardian (`uv-safe`)

![UV-Guardian Demo](./assets/demo.png)

A small PowerShell wrapper for `uv` aimed at reducing risks when installing Python dependencies (typosquatting, newly published releases, and build scripts).

## What It Does
- Applies an age window (`--exclude-newer`, for example 7 days) to avoid newly uploaded versions.
- Blocks source builds when applicable (`--no-build`).
- Shows helpful reminders/links before confirming (for example, checking the PyPI history or warning if a `.env` file is present in the directory).

## Scope and Limitations
- It is a local workflow aid; it does **not** replace a CVE scanner, code audit, or network isolation.
- Built for Windows (PowerShell); using `pwsh` on other systems may require adjustments.

## Installation
1. Open your profile: `notepad $PROFILE`
2. Add the `uv-safe` function and reload with `. $PROFILE`.

## License
MIT (see `LICENSE`).
