# Translator

> Translate a PDF into another language while keeping its text, tables, images and formatting. The foundation of a tool for writing and translating books with AI.

## Why Translator

Writing a book, and then translating it, should not mean losing time or meaning. Translator starts with the hardest part: translating a whole document without destroying its structure.

## What it does

Translates a PDF from one language to another while preserving:

- the **text** (translated),
- the **tables** (structure and cells translated),
- the **images** (copied back in place),
- the **formatting** (titles, subtitles, bold, italic),
- the **text inside images**, detected with OCR and shown as a translated caption.

### Translation engines

| Engine | Role |
| :----- | :--- |
| **DeepL** | Recommended: closest to the meaning and context. Needs an API key. |
| **Google Translate** | Default when no DeepL key is set. |
| **MyMemory** | Last-resort fallback. |

If one engine is unavailable (missing key, quota reached), Translator falls back to the next one, so a translation never stops because of a single service.

## Tech stack

- Python 3.9+
- `pdfplumber` and `PyMuPDF` to read the PDF, `ReportLab` to rebuild it
- `deep-translator` and the DeepL API for translation
- `pytesseract` (Tesseract OCR) for text in images
- `pytest` for tests

## Getting started

```bash
# 1. Clone the repository
git clone https://github.com/emmanuelakitikpa/translator.git
cd translator

# 2. Install (recommended)
pip install -e .
```

Or, without installing the package:

```bash
pip install -r requirements.txt
python run.py document.pdf
```

**Optional: OCR.** To translate text inside images, install [Tesseract](https://github.com/tesseract-ocr/tesseract) on your machine (`brew install tesseract tesseract-lang` on Mac, `apt install tesseract-ocr tesseract-ocr-fra` on Linux). Without it, Translator works normally and simply skips text in images.

**Optional: DeepL.**

```bash
export DEEPL_API_KEY="your-key-here:fx"   # Mac / Linux
```

On Windows PowerShell: `$env:DEEPL_API_KEY="your-key-here:fx"`. Free keys end with `:fx`, and Translator detects free and Pro keys automatically.

## Usage

```bash
# Pick a file with a file dialog (default if nothing is specified)
pdf-translator

# Direct command line
pdf-translator document.pdf -o document_fr.pdf --source en --cible fr

# As a Python module
python -m pdf_translator document.pdf --source en --cible fr
```

From Python code:

```python
from pdf_translator import translate_pdf

result_path = translate_pdf(
    "document.pdf",
    chemin_sortie="document_fr.pdf",
    source="en",
    cible="fr",
)
```

## Project structure

```text
src/pdf_translator/
├── extraction/     # reading the source PDF (text, tables, images, headers)
├── translation/    # translation engines, batching, deduplication
├── generation/     # rebuilding the translated PDF
├── core/           # blocks, pages, languages, errors
├── ocr.py          # text recognition in images
├── pipeline.py     # full orchestration (translate_pdf)
└── cli.py          # command line interface
tests/              # automated tests
```

## Known limits

- Bold and italic are detected per line, not word by word.
- Text inside images is translated and shown as a caption; the image itself is not modified.
- The result is a new PDF built from the extracted text, so it cannot be 100% identical to the original.

## Roadmap

- [x] PDF translation with tables, images, formatting and OCR
- [x] DeepL support with automatic fallback
- [ ] Web interface (an early prototype is in `api.py` and `frontend/`)
- [ ] AI-assisted book writing, chapter by chapter
- [ ] Support for more document formats

## Project status

In progress. This project is built in public.

## Author

**Emmanuel Akitikpa**, physics and chemistry student building AI systems.

[GitHub](https://github.com/emmanuelakitikpa) · [X](https://x.com/EAkitikpa) · [Substack](https://substack.com/@emmanuelakitikpa)
