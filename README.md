# ebook-typesetting-sop

An Agent Skill (`SKILL.md`) for converting scanned PDF books paired with PaddleOCR-VL structured JSON outputs into publication-grade, compact, searchable 16-kai (`185mm × 260mm`) LuaLaTeX PDFs, with strict compile, leakage, and visual QA gates.

## Overview

This skill codifies an end-to-end 6-step ebook typesetting SOP:

1. **Acquire Inputs**: Gather the scanned PDF and PaddleOCR-VL JSON (`.json.gz`) plus cropped figures onto the build environment.
2. **Audit Structure & Strip Noise**: Map exact chapter/appendix boundaries and filter out redundant scanned TOCs, raw print-page indexes, running headers/footers, and UI artifacts.
3. **Extract, Deduplicate & Optimize Figures**: Crop body figures via `pypdfium2` + `Pillow`, cluster and remove recurring decorative icons using 64-bit `dHash`, enforce no-upscale sizing, and optimize grayscale JPEGs to keep final PDFs compact.
4. **Generate 16-kai LuaLaTeX Source**: Build clean Chinese typography (`Noto Serif/Sans/Mono CJK SC` with `fontspec` + `babel`), multi-tier tables (`tabularx` / `longtable` / chunked `resizebox`), page-break-safe code frames, CJK-safe math, and Unicode sanitization.
5. **Double-Pass Compile & Zero-Defect Gates**: Run `lualatex` twice and verify `Errors: 0`, `Float too large: 0`, `Missing characters: 0`, plus a `pdftotext` leakage scan.
6. **Visual QA & Delivery**: Inspect a 6–9 page contact sheet before delivering the final PDF.

## Usage

Import `SKILL.md` into your Agent Skills directory or invoke it directly in compatible AI coding/assistant environments (such as Gemini, Claude Code, Codex, etc.).

See [`SKILL.md`](./SKILL.md) for the complete specification and gotchas.
