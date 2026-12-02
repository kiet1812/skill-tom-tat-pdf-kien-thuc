---
name: pdf-knowledge-slide-summary
description: >-
  Rewrite long lecture or textbook PDFs into concise, high-signal 16:9 Beamer
  knowledge slide decks focused on definitions, theorems, formulas, worked
  examples, and accompanying visual diagrams/graphs, using seamless two-rectangle
  square boxes, single-color horizontal rules, PDF bookmarks, and a strict
  two-color palette. Use when the user asks to summarize, condense, or redesign
  a lecture/course PDF into study slides (e.g., "tóm gọn file pdf", "viết lại
  slide gọn hơn trọng tâm định lý ví dụ", "condense lecture slides").
---

# PDF Knowledge Slide Summary

Convert long lecture slide decks or textbook chapters into a clean, exam-ready **16:9 LaTeX Beamer PDF** centered strictly on **Definitions, Theorems, Key Formulas, Procedures, Solved Examples, and Accompanying Illustrations**, complete with a **PDF Bookmarks outline (`phụ lục`)** for fast navigation in Foxit PDF / Adobe Reader.

---

## 1. Content & Illustration Rules (No Forced Page Limit)

1. **No forced page-count cap:**
   - **NEVER** squeeze or truncate content to hit an arbitrary page limit. Let the slide count grow naturally as needed so every topic, worked example, and accompanying diagram has clean breathing room without tiny text or overcrowding.
2. **Keep 100% of core examinable knowledge & core examples:**
   - Keep **100%** of **Definitions** (`Định nghĩa`), **Theorems / Criteria / Rules** (`Định lý`, `Hệ quả`, `Tiêu chuẩn`, `Quy tắc`), **Formula Tables**, and **Step-by-step Procedures** (`Quy trình`).
   - Keep **all representative Solved Examples** (`Ví dụ`) with complete step-by-step derivations and final answers. When a source slide only hints at a solution, write out the intermediate steps concisely.
3. **Preserve Accompanying Illustrations & Graphs (`figbar`):**
   - Whenever a Definition, Theorem, Worked Example, or Note in the source PDF has an accompanying graph, plot, or geometric diagram, **you MUST include a clean vector illustration (`pgfplots` / `TikZ`)** alongside it in the condensed deck.
   - Only merge/skip redundant multi-step animation slides (e.g., identical `(1/3)`, `(2/3)`, `(3/3)` frames) into a single clear illustration.
   - Every illustration MUST be placed inside a **`figbar`** container, which uses the **exact same horizontal 2-rectangle layout as `notebar`** (slim `2.2pt` left solid decorative bar + ~9%-tinted borderless body) and uses strictly the 2-color palette (`#1F77B4` and `#0F8A7E`).
4. **Drop low-yield filler & fix source defects:**
   - Remove lengthy proof slides and appendix proofs (keep at most a 1-line intuition or geometric meaning), redundant recap slides, and navigation buttons ("Xem chứng minh", "Trở lại định lý").
   - Fix obvious typos, broken spacing (`qquadb` $\to$ `\qquad b`), or duplicate columns in variation tables (`bảng biến thiên`) from the source PDF.
5. **Standard Deck Structure + PDF Bookmarks (`Phụ lục`):**
   - **Slide 1 (Cover):** Clean architectural title slide (`[plain]`) with `\bookmark[page=1,level=2]{Trang bìa}`.
   - **Slide 2 (Roadmap TOC):** 2-column summary grid with clickable `\hyperlink` targets to each section and `\bookmark[page=2,level=2]{Mục lục trọng tâm}` (matching Beamer's root `\section` level 2).
   - **Topic Slides:** Use `\section{...}` for each major topic and `\subsection{...}` before each content slide so `\usepackage[open,openlevel=2,numbered=false]{bookmark}` builds a 2-level Unicode navigation tree automatically for Foxit PDF / Adobe Reader.
   - **Final Slide (1-Page Cheat Sheet):** Under `\section{Tổng kết & Ghi nhớ}` — high-level grouped summary + "Lỗi hay mất điểm" exam checklist.

---

## 2. Visual Design Specification (Strict)

### A. Two-Color Palette
Use **only 2 primary colors** across the entire deck (default `#0F8A7E` and `#1F77B4`, or user-specified hex codes), plus neutral dark charcoal text (`#1E293B`) on a pure white background (`#FFFFFF`):
- **`TealMain` (`#0F8A7E`):** Theorems, Criteria, Rules, Procedures (`thmbox`), section badges, secondary curves/annotations, and accent notes.
- **`BlueMain` (`#1F77B4`):** Definitions, Formula Tables (`defbox`), frame titles, horizontal dividers, primary curves/bars, and page counter badge.
- **Examples (`exbox`), Notes (`notebar`), and Figures (`figbar`):** Select `BlueMain` or `TealMain` so adjacent columns balance visually without introducing a 3rd hue.

### B. Single-Color Horizontal Rules (`gạch ngang`)
- **EVERY horizontal rule (`\rule`) MUST use a single solid color (`BlueMain` `#1F77B4`):**
  - Frame title underline: `{\color{BlueMain}\rule{\textwidth}{1.5pt}}`
  - Cover slide divider: `{\color{BlueMain}\rule{126mm}{1.8pt}}`
  - Footer rule: `{\color{BlueMain!45!white}\rule{\dimexpr\paperwidth-14mm\relax}{0.5pt}}`
- Keep the top-left section badge in **`TealMain` (`#0F8A7E`)** for crisp two-color balance.
- **NEVER** split a single horizontal rule into two differently colored `\rule` segments.

### C. Seamless Two-Rectangle Square Boxes
Design all boxes (`defbox`, `thmbox`, `exbox`) and overall slide layout to match [sample-reference.pdf](./resources/sample-reference.pdf) (3-page sample covering title slide, clickable TOC, boxes, notes, figure box, header rule, and footer):
- **Two flush vertical rectangles:** A solid-color top rectangle containing the bold white title, touching directly against a softer ~9%-tinted bottom rectangle containing the content (`colback=BlueMain!9!white` or `TealMain!9!white`).
- **ZERO gaps, ZERO outer borders, ZERO horizontal divider line between the two rectangles:**
  - Always set `enhanced, frame hidden, sharp corners, arc=0pt, outer arc=0pt, boxrule=0pt, toprule=0pt, bottomrule=0pt, leftrule=0pt, rightrule=0pt, titlerule=0pt, boxsep=0pt`.
  - Always add `before title={\setbeamercolor{math text}{fg=white}}` and `\color{white}` in `fonttitle` so inline math inside dark headers renders white instead of dark charcoal.
- **Note Bar (`notebar`) & Figure Bar (`figbar`) — Two Horizontal Touching Rectangles (Slim Accent):**
  - Arrange two rectangles **side-by-side horizontally**: a slim decorative solid rectangle on the left (`borderline west={2.2pt}{0pt}{#1}`, like a Markdown `>` blockquote) touching flush with a soft ~9%-tinted rectangle on the right (`colback=#1!9!white, frame hidden, boxrule=0pt, sharp corners`). Keep the left bar slim (`2.0pt–2.4pt`, never bulky `4pt+`).

### D. Footer Alignment & Margins
- Use `\setbeamersize{text margin left=7mm, text margin right=7mm}`.
- Inside `\setbeamertemplate{footline}`, Beamer sets `\textwidth = \paperwidth`, so ALWAYS wrap the footer inside `\begin{beamercolorbox}[wd=\paperwidth,leftskip=7mm,rightskip=7mm,ht=6mm,dp=2.2mm]{footline}` and size the footer rule to `\dimexpr\paperwidth-14mm\relax`. This aligns both the left footer text and the right page badge (`n / N`) pixel-for-pixel with the `7mm` body margins.

### E. Typography
- Compile with **`xelatex`** using `fontspec` (`\setsansfont{Segoe UI}` / `\setmainfont{Segoe UI}` or another installed Unicode font with full Vietnamese diacritics) + `\usefonttheme[onlymath]{serif}` so prose is clean sans-serif while math stays crisp LaTeX serif.

---

## 3. Execution Workflow

1. **Inspect Source PDF & Environment:**
   - Run `pdfinfo "<source.pdf>"` and extract all slide text with `pypdf` (`PdfReader`) to map every section, definition, theorem, example, and **every figure/diagram** (`Hình ...`).
   - Render key/figure pages via `pdftoppm -png -r 150` whenever equations, tables, or graphs are unclear in plain text so vector redraws match the source figures faithfully.
   - Confirm `xelatex`, `bookmark.sty`, `pdftoppm`, and `PIL` (Pillow) are available.
2. **Plan Slide Blueprint, Figure List & Bookmark Tree:**
   - Map all sections, slides (taking as many slides as needed for clean readability), which vector `pgfplots`/`TikZ` figures go into `figbar` on each slide, and the 2-level `\section` / `\subsection` PDF bookmark hierarchy.
3. **Author `.tex` from Template:**
   - Keep all `.tex`, `.log`, `.aux`, `.png` build artifacts in a temporary/scratch working directory (never clutter the user's output folder).
   - Start from [beamer-template.tex](./references/beamer-template.tex) so every box definition (`defbox`, `thmbox`, `exbox`, `notebar`, `figbar`), single-color rule, bookmark setup, and `7mm` footer alignment is exact.
4. **Compile Twice & Check Logs + Bookmarks:**
   - Run `xelatex -interaction=nonstopmode -halt-on-error <name>.tex` **twice** (resolves `\inserttotalframenumber` and PDF bookmarks).
   - Verify `.log` has `0` errors, `0` `Missing character` warnings, `0` `Overfull \vbox` warnings, and minimal/zero `Overfull \hbox` warnings.
   - Inspect `pypdf.PdfReader("<name>.pdf").outline` to verify all Vietnamese bookmark titles exist cleanly without garbled encoding.
5. **Mandatory Visual QA (Render & Inspect at Full Resolution):**
   - Render all pages: `pdftoppm -png -r 160 <name>.pdf slide`.
   - Inspect contact sheets **AND inspect every single slide containing a diagram/graph (`figbar`) at full resolution** using `read_file` (never rely only on shrunk thumbnails for plots!).
   - Verify against [sample-reference.pdf](./resources/sample-reference.pdf):
     - `defbox`, `thmbox`, `exbox` render as two seamlessly touching rectangles (solid dark header + ~9% light tint body, zero border, zero gap/divider line, crisp white math in titles).
     - `notebar` and `figbar` render as two horizontally touching rectangles with a slim `2.2pt` left decorative bar.
     - **Zero white background patches (`fill=white`)** on `\fboxhl` or plot labels inside tinted boxes.
     - Every horizontal rule (`gạch ngang`) is **one color only (`#1F77B4`)**.
     - Footer text (`Môn học | ...`) and page badge (`n / N`) align cleanly with the `7mm` left/right edges of the boxes.
     - **Zero label/tick/curve overlaps** and zero clipped exponents/titles in any vector plot.
   - Fix any visual defects, recompile twice, and re-verify before exporting.
6. **Export Clean PDF:**
   - Copy **only** the verified final `.pdf` to the user's target folder and verify page count and file size.

---

## 4. Common LaTeX / Beamer Pitfalls to Avoid

- **Footer flush against window edge:** Inside `footline`, `\textwidth` defaults to `\paperwidth`. Always use `[wd=\paperwidth,leftskip=7mm,rightskip=7mm]` and `\rule{\dimexpr\paperwidth-14mm\relax}{0.5pt}` so the footer respects the `7mm` body margins.
- **Missing or garbled PDF bookmarks in Foxit/Adobe:** Always load `\usepackage[open,openlevel=2,numbered=false]{bookmark}` and `\hypersetup{unicode=true}` and keep `\bookmark[page=...,level=2]{...}` at the same root level as Beamer's `\section`.
- **Dark math inside solid box titles:** Always include `before title={\setbeamercolor{math text}{fg=white}}` alongside `coltitle=white` and `fonttitle=\bfseries\small\color{white}`.
- **Hidden gap or border in `tcolorbox`:** Always include `frame hidden, boxrule=0pt, titlerule=0pt, boxsep=0pt` so `defbox`, `thmbox`, and `exbox` appear strictly as two touching rectangles with no divider line.
- **Two-color horizontal rule bug:** Never place two `\rule` commands with different colors side by side.
- **Cover slide overlap:** Anchor the main title `minipage` to `current page.north west` (`yshift=-12mm`) and the bottom info bar to `current page.south west` (`yshift=9mm`).
- **Overflow in 3-column layouts or asymptote plots:** Use `\footnotesize` in tight columns, break long `align*` chains cleanly, and use `restrict y to domain=...` + split domains around poles (e.g., $1/x^2$) in `pgfplots`.
- **White background patches inside tinted boxes:** NEVER use `fill=white` on `\fboxhl` or on `pgfplots` labels inside tinted `figbar` / `thmbox` frames — always use `fill=none` (transparent) so the ~9% tint flows cleanly behind formulas and annotations.
- **`pgfplots` label or tick collisions:** Put curve equations cleanly in `title={...}` above the axis or in open quadrants well away from curves; when bars/curves occupy the negative region below $Ox$, place `x`-axis tick labels cleanly **above** $Ox$ (`\node[above]`).
