---
name: ebook-typesetting-sop
description: Convert scanned PDF books paired with PaddleOCR-VL structured JSON into publication-grade, compact, searchable 16-kai (185mm x 260mm) LuaLaTeX PDFs on the Cloud VM and sync deliverables to Google Drive. Use whenever the user asks to typeset, reformat, or run the ebook typesetting SOP on a scanned PDF + OCR JSON, says "按精排 SOP 处理", "做电子书精排", "把扫描版 PDF 排成精排完整版", or uploads a screenshot/filename of a PDF and its PaddleOCR JSON for cloud typesetting.
---
# Ebook Typesetting SOP

Convert scanned PDF ebooks and their PaddleOCR-VL structured JSON outputs into clean, compact, searchable 16-kai (185mm x 260mm) LuaLaTeX full editions on the Cloud VM, passing strict compile, leakage, and visual QA gates before delivery to chat and Google Drive.

## When to Use

- The user provides a scanned PDF and a matching PaddleOCR-VL JSON (in Google Drive or local folders) and asks to typeset or clean it into a publication-grade PDF.
- The user references the "电子书精排 SOP", "精排完整版", or asks to run the standard cloud ebook pipeline on a new book.
- The user wants to recompile or fix OCR leakage, recurring icons, or table overflow in a previously typeset book.

## Steps

### 1. Acquire Inputs on the Cloud VM

1. Locate the source PDF and PaddleOCR-VL JSON (check Google Drive first if the user notes they are in Drive, or local connected folders if the JSON exceeds the 10 MB Drive download limit).
2. Transfer compressed JSON (`.json.gz`) and cropped body figures (`.tar.gz`) to the Cloud VM workspace so all heavy LaTeX building, compilation, QA, and Drive delivery run on the Cloud VM.

### 2. Audit Structure and Strip Noise

1. Parse the JSON (`layoutParsingResults` or top-level page list) and inspect block labels (`doc_title`, `paragraph_title`, `text`, `algorithm`, `table`, `display_formula`, `image`/`chart`/`figure`, `vision_footnote`).
2. Map exact 1-indexed PDF page boundaries for front matter, chapters, and appendices.
3. Exclude redundant scanned TOCs, raw print-page indexes (whose page numbers do not match the re-typeset book), duplicate title/copyright pages, running headers/footers, and UI or margin artifacts (such as `Ln: X Col: Y`, recurring sidebar progress labels, or screenshot status bars).

### 3. Extract, Deduplicate, and Optimize Figures

1. Render only body pages that contain meaningful figures using `pypdfium2` and `Pillow`, crop by `block_bbox`, and auto-trim white borders via `ImageChops`.
2. Run 64-bit perceptual hash (`dHash`) clustering across all cropped figures (Hamming distance <= 8) and automatically remove any recurring decorative icon or badge appearing 3 or more times across the book.
3. Enforce a strict no-upscale rule when sizing figures in LaTeX: cap rendered width at `min(wf, 0.90)\linewidth` (never enforce an artificial minimum width floor like `0.45\linewidth` that blows up small icons).
4. Prefer pure vector PDF extraction when the source embeds vector charts; otherwise save grayscale JPEG crops (max width 620-840px, quality 46-68) so the final PDF stays compact (ideally under 7 MB for reliable Google Drive upload).

### 4. Generate Publication-Grade 16-kai LuaLaTeX Source

1. Use the proven Cloud VM stack without missing-package dependencies (`xeCJK`, `titlesec`, `titletoc`, `tcolorbox`, and `enumitem` are avoided):
   - Geometry: `paperwidth=185mm, paperheight=260mm`, `10.5pt` body, `1.34` line spread, `2em` Chinese paragraph indent.
   - Fonts: `fontspec` + `babel` (`\babelprovide[import, main]{chinese}`) with `Noto Serif CJK SC` (body), `Noto Sans CJK SC` (headings/TOC/tables), and `Noto Sans Mono CJK SC` (code blocks).
   - TOC: Pure LaTeX `\l@chapter` with `4.4em-4.8em` label width so Chinese chapter and appendix labels never collide with titles.
2. Render structured blocks cleanly:
   - Compact tables (<= 5 cols, < 12 rows): `booktabs` + `tabularx`.
   - Tall tables (>= 12 rows, <= 8 cols): `longtable` with repeated headers (`\endfirsthead` / `\endhead`) and continuation footer so tables never overflow bottom margins.
   - Ultra-wide tables (> 5-8 cols): chunked `\resizebox{\linewidth}{!}` (<= 20-22 rows per chunk).
   - Code blocks (`algorithm`): page-break-safe monospace frames using `Noto Sans Mono CJK SC`, collapsing duplicated `>>> >>>` prompts and replacing blank lines with `\mbox{}` to prevent `There's no line here to end` errors.
   - Math: wrap CJK runs inside `\text{...}` and clean OCR pseudo-math arrows (`$\rightarrow$`, `$\underline{\qquad}$`) before escaping; drop isolated arrow-only blocks.
3. Sanitize Unicode missing glyphs (subscripts, checkboxes, ligatures, stray Mongolian/Yi/PUA OCR noise). Use only plain visible ASCII placeholders (never `\x00` control bytes) when escaping backslashes before braces.

### 5. Compile Twice and Enforce Strict Quality Gates

1. Run `lualatex -interaction=nonstopmode <book>.tex` twice to resolve TOC and cross-references.
2. Verify pass-2 compilation log achieves all three zero-defect gates:
   - `Errors: 0`
   - `Float too large: 0`
   - `Missing characters: 0`
3. Run a post-compile `pdftotext` leakage scan on the compiled PDF to confirm zero leaked LaTeX tokens (`rightarrow`, `leftarrow`, `\frac`, `\mathrm`, `\{}`, raw `$ ... $`) and zero UI status-bar residue (`Ln: \d+ Col: \d+`).

### 6. Visual QA and Dual Delivery

1. Render a 6-to-9-page contact sheet via `pypdfium2` and `Pillow` covering title page, TOC, chapter openers, code/formula blocks, tall tables, paired figures, and appendices, and inspect visually.
2. Fix any clipping, overflow, or orphan artifacts before delivery.
3. Deliver the final PDF in chat and upload to Google Drive as `<书名>（精排完整版）.pdf`.

## Gotchas

- Never use non-printable control characters (such as NUL `\x00`) in shell commands or inline Python strings; use plain ASCII tokens like `ZXQBACKSLASHZXQ` when escaping backslashes before `{` and `}`.
- Always escape `{` and `}` before substituting `\textbackslash{}` or braces inside `\textbackslash{}` will be double-escaped into `\{}`.
- If Google Drive upload fails with HTTP 413, re-optimize grayscale JPEG figure quality/width to bring the final PDF below ~7 MB and recompile.
- Never pair two wide figures (`wf >= 0.62`) side-by-side; keep wide charts full-width centered with `height<=0.38\textheight,keepaspectratio`.
