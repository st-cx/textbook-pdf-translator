# Textbook PDF Translator

[简体中文](./README.md) | **English**

Translate English textbooks into Chinese while **keeping the original equations and code**. Paragraphs wrap onto new lines and pages, with the source page number in the margin so you can look up the original exercise. The tool accepts digital PDFs, scans, old hidden OCR layers and mixed documents, even without bookmarks.

[Release candidate source](https://github.com/st-cx/textbook-pdf-translator/releases/tag/v2.0.0-rc.8) · [Installation](docs/INSTALL.md) · [Desktop guide](docs/AUTOMATIC.md) · [Scanned PDFs](docs/SCANNED_PDF.md) · [Validation](docs/VALIDATION.md)

> **2.0.0-rc.8 is a release candidate.** Automatic mode produces a reading draft and flags passages left in English. No large textbook has completed translation and full visual review. Try three pages first and check the equations, captions and page breaks.

| [English source PDF](examples/original-demo/generated/original-counting-en.pdf) | [Reflowed Chinese PDF](examples/original-demo/generated/native/counting-native-zh.pdf) |
| :---: | :---: |
| ![English page with inline math, a fraction and Python code](examples/original-demo/generated/source-preview.png) | ![Chinese paragraphs reflowed around the same equations and code](examples/original-demo/generated/native/preview-001.png) |

Compare the fraction and Python code on the two pages. This [original example](examples/original-demo) uses known coordinates and a human translation to demonstrate layout. It does not test OCR or translation quality. You can also compare the [image-only source](examples/original-demo/generated/original-counting-image-only.pdf) with its [Chinese output](examples/original-demo/generated/raster/counting-raster-zh.pdf).

## Try three pages

Tested on **Windows x64 with 64-bit Python 3.13 and Typst 0.15.1**. The installer creates `.venv`, installs dependencies, downloads and verifies Typst, and prepares local recognition models. The first installation needs internet access. If you extracted the source ZIP, run just the last line from the project root.

```powershell
git clone https://github.com/st-cx/textbook-pdf-translator.git
cd textbook-pdf-translator
powershell -ExecutionPolicy Bypass -File .\安装依赖.ps1
```

### Create a reading draft on the desktop

1. Copy `config.example.json` to `config.json`. Set your provider URLs, models, keys, prices and limits. The example prices are placeholders. Keep the file private. Recognition runs locally. External APIs receive the material needed for translation or review.
2. Double-click `开始翻译.bat`. Choose a PDF and a new job folder. Enter `1-3` for the physical PDF pages. Select translation and review models separately and click 开始 / 继续翻译 (Start or resume). Concurrency defaults to 32 and accepts 1–32. Lower it if your provider throttles requests.
3. In the job folder, open `reading_draft`. Read `*_中文阅读稿.pdf` alongside `阅读稿检查清单.html`. Use the checklist to locate untranslated text, uncertain equation boundaries and figure placement issues in the source PDF.

**To resume**, keep the original PDF in place and choose the same job folder. 安全停止 (Safe stop) waits for the current batch to save. Once stopped, 只生成阅读稿 (Generate draft only) reuses saved translations without calling a model. Use a new folder when changing books or page ranges. [Desktop instructions in Chinese](docs/AUTOMATIC.md)

### Run each stage from PowerShell

Prepare the source first. Check text recognition and equation boundaries before making paid requests.

```powershell
.\.venv\Scripts\python.exe translate_pdf.py "book.pdf" --stage prepare --pages 1-3 --out "sample" --no-legacy-import
```

These commands use the provider names `example` and `example-review` from the configuration template. Substitute your own names if you changed them. The strict workflow stops at known blocking source issues. Automatic mode can flag affected passages and continue the draft.

```powershell
.\.venv\Scripts\python.exe translate_pdf.py --out "sample" --stage translate --provider example --workers 2
.\.venv\Scripts\python.exe translate_pdf.py --out "sample" --stage review --review-provider example-review --workers 2
.\.venv\Scripts\python.exe translate_pdf.py --out "sample" --stage layout
.\.venv\Scripts\python.exe translate_pdf.py --out "sample" --stage qa
```

Rerun layout without repeating recognition or translation. Agent workers can claim and submit tasks through `tp_worker.py` without a translation API. [Workflow](docs/WORKFLOW.md) · [Installation help](docs/INSTALL.md)

## What stays intact

- **Equations and code.** Digital pages reuse original vector objects. Scanned pages use image crops. Each protected object has a placeholder checked for omissions, duplicates and edits. Old OCR text is treated as a hint.
- **Paragraphs and page numbers.** Body text uses 10.5 pt, exercises 9.5 pt, and captions and footnotes 8.5 pt. Pagination accounts for captions, explanations and related questions. If the printed page number is uncertain, the margin shows the physical PDF page.
- **Diagram labels.** When the Chinese text cannot fit, a draft can retain the verified English label while showing the surrounding translation. Retained labels are excluded from the displayed Chinese count. Strict layout still flags them.

<details>
<summary>Checks for equations, arguments and page design</summary>

- Verified [display equations](evidence/display-math-layout-20261023.json) can occupy a block with short notes attached. Exercise numbers align with the first line of prose. Oversized equations stay at their original size and raise a warning.
- [Argument review](docs/ARGUMENTS.md) checks the premises, divider, conclusion and markers together. Definition backgrounds and margin labels follow paragraphs. Final checks cover native CMYK colors and font resources. [Design panels](docs/DESIGN_PANELS.md)
- The tool measures ink bounds using the embedded font, glyph ID and text matrix, then checks the saved object for lost overhangs and terminal strokes. Missing fonts and unsupported rotation remain visible issues. Chinese names for Landau notation stay together across line breaks.
- [Experimental review rules](docs/EXPLICIT_REVIEW.md) check verified units, dates, months, centuries and continuous text spanning source pages for omissions or duplicates after reordering.

</details>

## What has been checked

The [Rosen progress report](docs/ROSEN_PROGRESS.md) maps all 1,118 source pages to 1,446 output pages in rc.8. Of 28,579 elements requiring translation, 26,534 appear in Chinese. Eleven output pages retain the full original. The 1,748 open source diagnostics include concerns about equation crops, subscripts, superscripts and figure associations. They do not represent a count of confirmed mathematical errors.

The release addresses repeated request failures blocking later translations, fragmented diagrams and duplicate photo assignments. [Repair scope](docs/READING_REPAIR.md) · [Completion criteria](docs/CONVERGENCE.md) · [Original risks](evidence/ordinary-math-ink-risk-20261022.json) · [Local regression results and file hashes](evidence/source-regressions-20261030-convergence-v2.json)

<details>
<summary>Historical samples and their checks</summary>

| Internal sample | Pages in → out | Results |
| --- | ---: | --- |
| Representative digital pages from Rosen | 24 → 25 | 635 valid translations, 458 semantic reviews, 796/796 protected objects passed pixel checks, two banners documented separately, four warnings |
| Consecutive pages from Rosen | 7 → 7 | 142 translations, 111 reviews, 421/421 protected objects passed pixel checks, three warnings |
| Scanned Weiss pages without text or an outline | 3 → 3 | All 27 translations independently reviewed, 36/38 objects passed pixel checks, two small variables checked visually, seven warnings |

These 35 output pages came from rc.2. A separate seven-page source66 sample had 186 valid translations, 212/212 output objects passing pixel checks, no automated errors and one warning. A pixel match checks the output against a crop. It cannot establish whether the crop captured the whole formula. Semantic sampling also leaves unreviewed passages. [Validation details](docs/VALIDATION.md)

</details>

## Architecture and dependencies

```mermaid
flowchart LR
  PDF[Digital or scanned PDF] --> Parse[Local parsing and source tracking]
  Parse --> Model[Book / Element / Asset]
  Model --> DB[SQLite tasks and rules]
  DB --> API[Concurrent API requests]
  DB --> Agent[Agent workers]
  API --> Check[Submission checks and semantic review]
  Agent --> Check
  Check --> Typst[Chinese layout with Typst]
  Typst --> QA[Page mapping and output checks]
```

| Component | Role |
| --- | --- |
| BabelDOC 0.6.4 | Character, font, paragraph and formula parsing |
| Typst 0.15.1 | Line breaks, columns, pagination and equation placement |
| PyMuPDF 1.28.2 | Source objects, image and vector PDF handling and output checks |
| RapidOCR 3.10.0 + ONNX Runtime 1.31.0 | Local text recognition with model provenance and checksums |
| DocLayout-YOLO + Pix2Text MFD | Layout and equation detection checked against the source image |
| PDFMathTranslate-next | Design reference for provider protocols, throttling and caching |

<details>
<summary>Task distribution, rate limits and recovery</summary>

API and agent workers share SQLite tasks, leases, versioned rules and submission checks. Provider pools share work according to capacity and quotas, retaining cooldowns across batches. Review uses a separately selected model. Optional `thinking` and `reasoning_effort` fields are omitted by default. [Routing guide](docs/MODEL_ROUTING.md)

Each request contains at most six complete elements. Larger groups include the full frozen source group as read-only context. Truncated batches can split, while a truncated single element stays pending. Repeated failures are logged so later work can continue. Each task has a limit of 128 requests including inline review. Valid partial results survive interruptions, and individual passages can be redone.

</details>

The project combines existing tools for textbook layout. Hosted CI and controlled comparisons of speed, cost and quality are still pending. Complex layouts, text inside figures, noisy scans and formula boundaries can require manual correction. [Architecture](ARCHITECTURE.md) · [Comparison and provenance](docs/INNOVATION.md) · [Limitations](docs/LIMITATIONS.md) · [Changelog](CHANGELOG.md)

## Contributing and licensing

Small synthetic examples that can be shared publicly, diagnostics and fixes are welcome. [Contributing](CONTRIBUTING.md)

Project code uses [AGPL-3.0-or-later](LICENSE). Dependencies, models and fonts retain their respective licenses. The repository excludes textbooks, their translations, private jobs, credentials, weights and runtime Chinese fonts. It includes four small, original test fonts. See [third-party notices](THIRD_PARTY.md) for conflicting upstream MIT and AGPL statements about MFD weights.
