# pdf_tools Usage

`pdf_tools` provides both a command-line interface (`pdftools` or `python -m pdf_tools`) and a Python library (`PDFTools`) for counting pages, extracting page ranges, and converting PDF page ranges to Markdown.

All page numbers are **1-indexed** and ranges are **inclusive**.

## Command-Line Interface

Invoke the CLI via the installed `pdftools` command or `python -m pdf_tools`:

```bash
pdftools --version
pdftools --help
```

### `count`

Print the total number of pages in a PDF.

```bash
pdftools count PDF
```

Example:

```bash
pdftools count document.pdf
```

### `extract`

Extract one or more pages or page ranges into a new PDF. Parent directories for `OUTPUT` are created automatically.

```bash
pdftools extract PDF OUTPUT RANGES... [-f | --force]
```

Arguments and options:
- `PDF`: Path to the input PDF file (must exist).
- `OUTPUT`: Path to the destination PDF file.
- `RANGES`: One or more single pages (`5`) or inclusive ranges (`10-20`). Ranges may overlap and are appended in the order given.
- `-f`, `--force`: Overwrite `OUTPUT` if it already exists.

Examples:

```bash
# Extract a single page
pdftools extract document.pdf page5.pdf 5

# Extract multiple ranges and overwrite existing output
pdftools extract document.pdf selection.pdf 1-5 10-15 20 --force
```

Output:

```text
Extracted pages to: selection.pdf
```

### `markdown`

Convert one or more pages or page ranges from a PDF into Markdown using `MarkItDown`.

```bash
pdftools markdown PDF RANGES... [-o | --output PATH] [-f | --force]
```

Arguments and options:
- `PDF`: Path to the input PDF file (must exist).
- `RANGES`: One or more single pages (`5`) or inclusive ranges (`10-20`).
- `-o`, `--output PATH`: Write Markdown output to a file instead of stdout.
- `-f`, `--force`: Overwrite the output file if it already exists (used with `-o`).

Examples:

```bash
# Print Markdown for pages 1-3 to stdout
pdftools markdown document.pdf 1-3

# Save Markdown for multiple ranges to a file, overwriting if present
pdftools markdown document.pdf 1-3 7 10-12 -o notes.md -f
```

Output when `-o` is used:

```text
Markdown written to: notes.md
```

## Python API

Public exports from `pdf_tools`:
- `PDFTools`
- `PdfPath` (`Union[str, Path]`)
- `PageRange` (`Tuple[int, int]`)
- `__version__`

### Initialization

```python
from pdf_tools import PDFTools

# Default MarkItDown client
tools = PDFTools()

# Or supply a custom MarkItDown instance
from markitdown import MarkItDown

tools = PDFTools(markitdown_client=MarkItDown())
```

### `get_page_count(pdf_path: PdfPath) -> int`

Return the total number of pages in a PDF.

```python
page_count = tools.get_page_count("document.pdf")
```

### `extract_page_range(pdf_path, output_path, start_page, end_page, *, overwrite=False) -> Path`

Write a single inclusive 1-indexed page range to a new PDF and return the output `Path`.

```python
output_path = tools.extract_page_range(
    pdf_path="document.pdf",
    output_path="slice.pdf",
    start_page=2,
    end_page=5,
    overwrite=True,
)
```

### `extract_page_ranges(pdf_path, output_path, *, ranges, overwrite=False) -> Path`

Write one or more inclusive `(start_page, end_page)` ranges to a new PDF and return the output `Path`. Ranges can overlap and are appended in order. Parent directories are created automatically.

```python
output_path = tools.extract_page_ranges(
    pdf_path="document.pdf",
    output_path="combined.pdf",
    ranges=[(1, 5), (10, 15), (20, 20)],
    overwrite=True,
)
```

### `markdown_from_range(pdf_path, start_page, end_page) -> str`

Convert a single inclusive page range to Markdown text.

```python
markdown_text = tools.markdown_from_range(
    pdf_path="document.pdf",
    start_page=1,
    end_page=3,
)
```

### `markdown_from_ranges(pdf_path, *, ranges) -> str`

Build an in-memory PDF containing the requested page ranges in order and convert it to Markdown via `MarkItDown.convert_stream`.

```python
markdown_text = tools.markdown_from_ranges(
    pdf_path="document.pdf",
    ranges=[(1, 3), (8, 10)],
)
```

## Errors and Troubleshooting

- **Existing output file**: `extract_page_range` and `extract_page_ranges` raise `FileExistsError` unless `overwrite=True`. In the CLI, both `extract` and `markdown -o` exit with code `1` unless `-f` / `--force` is passed.
- **Invalid page ranges**: `ValueError` is raised when `ranges` is empty, any page number is `< 1`, `start_page > end_page`, or `end_page` exceeds the PDF's total page count.
- **Invalid CLI range syntax**: Ranges must be single integers (`5`) or `start-end` pairs (`10-20`). Malformed ranges raise a CLI error (`Invalid range format: ...` or integer parsing error).
- **Missing input file**: `get_page_count` raises `FileNotFoundError`; CLI commands validate input PDF existence via Click.

## Running Tests

```bash
pytest
```
