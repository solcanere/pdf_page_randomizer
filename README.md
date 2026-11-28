# Page Weave — Codex guide

Page Weave is a static, single-page browser app for creating landscape slide decks and combining pages from two or three PDFs into a seeded, shuffled meeting presentation. Files are processed locally in the browser; the app does not upload them.

## Current status

As of 2026-11-27, the requested app flows and current editor quality-of-life features are implemented. There are no known open implementation items. Treat future improvements as new requests and add them here only when the user identifies concrete follow-up work.

The app interface is in Simplified Chinese (`lang="zh-CN"`). Keep all new user-facing labels, accessibility text, status messages, and errors in Simplified Chinese. Keep code identifiers, PDF/JSON formats, and download filenames stable unless a change is specifically needed.

## Run and deploy

- Open `index.html` in a modern browser, or serve the repository as a static site.
- GitHub Pages is configured through `_config.yml` (Jekyll Cayman theme). There is no build step or package manager configuration in this repository.
- PDF.js 3.11.174 and its worker are loaded from cdnjs. PDF loading and rendering therefore require network access to that CDN.
- jsPDF 2.5.1 is loaded from cdnjs for slide deck PDF export. PDF export also requires network access to that CDN.
- Example PDFs live in `resources/`; they are not loaded by the app automatically.

## Create a slide deck

- The **创建分享页面** editor uses a white 16:9 landscape canvas (1280 × 720 coordinate space).
- Add pages, text items, and images. Drag items on the canvas; selected text can be edited, resized, and recolored from a small swatch palette in the inspector, and images can be resized. Items can be deleted.
- Selected items show a corner resize handle and a rotation handle. Text resizing changes its font size; image resizing preserves its aspect ratio. Rotation is saved with the editable deck and included in PDF export.
- Font size and image width are numeric text fields with a numeric keyboard hint; focusing selects the current value for easy replacement. Typing does not change the canvas. Commit with Enter or by leaving the field; font size is clamped to 12–160 and image width to 30–1280. Empty or nonnumeric entries revert to the current value.
- **保存可编辑演示文稿** downloads a `page-weave-deck.json` file, and **打开可编辑演示文稿** restores one in this browser. This file is useful if the author wants to continue editing before PDF export.
- **下载 PDF** exports the pages in order as a multi-page landscape PDF. Upload that PDF under **选择 PDF 文件** to include it in a later shuffled presentation.
- The editor does not auto-save. Download the editable deck to preserve work between visits. Both the JSON deck and exported PDF are generated in-browser; there is no server-side storage.

## User flow

The initial screen offers two separate modes: **创建页面** and **分享 PDF**. Only one mode is shown at a time; **返回首页** returns to the mode chooser.

In **分享 PDF** mode:

1. Select the first and second PDF; a third is optional. Files are read with the browser File API.
2. Enter an integer seed from 1 through 999, or choose **随机生成种子**.
3. Choose **打乱页面**. Each PDF's page list is independently shuffled, then the lists are interleaved into one sequence.
4. Navigate with the **上一页**/**下一页** buttons or left/right arrow keys. The viewer shows the current page, document/page identity, and a small preview of the next page. **返回设置** returns to setup.

The same files and seed produce the same order. A different file selection clears the in-memory PDF references and hides the current presentation.

## Code map

The UI, styling, and JavaScript are all in `index.html`. The script is an immediately invoked function expression, so its state and helpers stay private to that page.

### Slide editor

- `slides`, `slideIndex`, and `selectedItem` hold the editor document and selection. Each page has an `items` array containing text or image records in the 1280 × 720 coordinate system.
- `drawSlide()` paints the active page and selection outline onto `#slideCanvas`. `syncInspector()` reflects the current selection in the form controls.
- `itemBox()`, `itemCenter()`, and `pointInItemSpace()` calculate item bounds and rotation-aware pointer positions. Canvas pointer handlers select, move, resize, and rotate items.
- `addEditorItem()`, page buttons, and toolbar handlers create, delete, navigate, and edit pages/items.
- `saveDeck` and `loadDeck` serialize/restore the versioned `page-weave-deck` JSON format. Image data is embedded as data URLs, so the deck file is self-contained.
- `exportPdf` paints each page and uses jsPDF to save a multi-page landscape PDF.
- `downloadBlob(blob, filename)` creates a temporary object URL and triggers a browser download.

### State and event wiring

- `$ (id)` is a short `document.getElementById` lookup helper (written as `$(id)` in the source).
- `fileInputs`, `names`, and `pdfs` track the three file controls, displayed filenames, and loaded PDF.js documents. `sequence`, `current`, and `renderToken` track the presentation and async rendering.
- File input `change` handlers update the filename, clear loaded documents and the sequence, hide the viewer, and clear status.
- The `shuffle` click handler validates PDF.js, the seed, and the two required files; reads selected files; builds the sequence; opens presentation mode; and renders the first page. Errors are displayed in the status area.
- The `randomSeed` handler chooses a seed from 1–999.
- Previous/Next and keyboard handlers change the current index and call `showPage()`. Keyboard navigation is ignored while an input has focus.
- The resize handler re-renders to fit the stage. A `MutationObserver` keeps the `presenting` body class aligned with the viewer's `hidden` state.

### Helpers

- `setStatus(message, error)` writes status text and applies the error or normal color.
- `rngFromSeed(seed)` returns a deterministic Mulberry32-style pseudo-random number generator. The seed is coerced to an unsigned 32-bit integer.
- `shuffledPages(count, source, random)` creates one-based page references for a PDF and shuffles them in place using Fisher–Yates.
- `weave(queues, random)` starts at a randomly selected queue and takes one page at a time in round-robin order, skipping exhausted queues.
- `canvasScale(page, maxWidth, maxHeight)` computes a fit scale for the available canvas area, capped at 2.2×.
- `paint(entry, canvas, width, height)` fetches a page from its source PDF, sizes the canvas, and renders it through PDF.js.
- `showPage()` updates the counter and navigation controls, renders the current page and (if present) the next-page preview, and reports render errors. `renderToken` prevents an older async render from overwriting a newer one.

## Notes to remember

Keep durable project context here so future Codex sessions can pick it up. Add dated bullets as decisions or useful discoveries arise; update or remove stale notes when the code changes.

- **2026-11-27:** This is intentionally a no-build static app; do not assume a package manager, framework, or test suite exists.
- **2026-11-27:** PDF.js and its worker are external CDN dependencies. The app needs connectivity to load them, though selected PDF bytes stay in the browser.
- **2026-11-27:** The first two PDF slots are required; the third is optional. Seeds are restricted by the UI and validation to integers 1–999.
- **2026-11-27:** The sample PDFs under `resources/` are repository assets only; no code currently references them.
- **2026-11-27:** The interface is Simplified Chinese. Keep new visible UI and accessibility text in Simplified Chinese.
- **2026-11-27:** The editor supports canvas drag, corner resize, and rotation for text and image items. The right inspector stays synchronized with text size, color, and image width.
- **2026-11-27:** Inspector font size and image width commit on Enter or blur so multi-digit values can be entered without changing the canvas mid-entry. Values are clamped to font size 12–160 and image width 30–1280; invalid entries revert.
- **2026-11-27:** The app is considered complete for the currently requested scope; there are no known open items. Update this status when concrete follow-up work is requested or discovered.

## Making changes

Keep the single-file structure unless the project grows enough to justify introducing a build system. Preserve the privacy behavior: process selected PDF data client-side and do not add uploads or remote storage without an explicit product decision. Keep this README's function map and notes current when behavior or architecture changes.
