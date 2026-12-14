# pdf_tools

PDF manipulation and Markdown conversion toolkit. Extract page ranges from PDFs and convert them to Markdown using a Python API or command-line interface.

## Features

- Count pages in PDF files
- Extract single pages or multiple page ranges to a new PDF
- Convert selected PDF page ranges to Markdown via `MarkItDown`
- Programmatic Python API (`PDFTools`) and CLI (`pdftools` / `python -m pdf_tools`)

## Installation

Requires Python 3.10 or later.

```bash
pip install -e .
```

Or install dependencies directly:

```bash
pip install -r requirements.txt
```

## Quick Start

### Command Line Interface

```bash
# Count pages
pdftools count document.pdf

# Extract a single page or multiple ranges
pdftools extract document.pdf output.pdf 5
pdftools extract document.pdf output.pdf 1-5 10-15 20 --force

# Convert page ranges to Markdown (stdout or file)
pdftools markdown document.pdf 1-10
pdftools markdown document.pdf 1-10 -o output.md --force
```

The CLI can also be invoked as a module with `python -m pdf_tools`.

### Python API

```python
from pdf_tools import PDFTools

pdf = PDFTools()

count = pdf.get_page_count("document.pdf")

pdf.extract_page_range(
    pdf_path="document.pdf",
    output_path="output.pdf",
    start_page=10,
    end_page=20,
)

pdf.extract_page_ranges(
    pdf_path="document.pdf",
    output_path="combined.pdf",
    ranges=[(1, 5), (10, 15), (20, 20)],
    overwrite=True,
)

markdown = pdf.markdown_from_range(
    pdf_path="document.pdf",
    start_page=1,
    end_page=10,
)
```

See [USAGE.md](USAGE.md) for full CLI options, API signatures, and error behavior.

## Project Structure

- `pdf_tools/pdf_tools.py` — `PDFTools` class and `PdfPath` / `PageRange` type aliases
- `pdf_tools/cli.py` — Click-based `pdftools` CLI (`count`, `extract`, `markdown`)
- `pdf_tools/__init__.py` — Public package exports and `__version__`
- `pdf_tools/__main__.py` — Module entry point for `python -m pdf_tools`
- `tests/test_pdf_tools.py` — Pytest suite for page counting, extraction, and Markdown conversion

## Dependencies

- `click>=8.1.0` — Command-line interface
- `markitdown==0.1.3` — PDF-to-Markdown conversion
- `PyPDF2>=3.0.0` — PDF reading and page slicing
- `reportlab>=4.0.0` — PDF generation (used in tests)
