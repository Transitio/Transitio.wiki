# Transitio.Office

Generate PDF, Word (.docx) and Excel (.xlsx) files from scratch in .NET — fluent builder API, built on the base class library alone, with zero third-party dependencies.

[![NuGet](https://img.shields.io/nuget/v/Transitio.Office)](https://www.nuget.org/packages/Transitio.Office)

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [PDF](#pdf)
- [Word](#word)
- [Excel](#excel)
- [Text](#text)
- [Images](#images)
- [Dependencies](#dependencies)
- [Not in This Version](#not-in-this-version)
- [Documentation](#documentation)
- [License](#license)
- [FAQ](#faq)

---

## Installation

```
dotnet add package Transitio.Office
```

**Requirements:** .NET 8.0 or later (net8.0, net10.0).

---

## Quick Start

```csharp
using Transitio.Office;

new WordDocumentBuilder()
    .AddParagraph("Hello from Transitio.Office")
    .Save("hello.docx");
```

```csharp
new ExcelWorkbookBuilder()
    .AddSheet("Summary", sheet => sheet
        .AddRow("Name", "Count")
        .AddRow("Widgets", 42))
    .Save("report.xlsx");
```

```csharp
new PdfDocumentBuilder()
    .AddFlow(flow => flow.AddParagraph("Hello from Transitio.Office"))
    .Save("hello.pdf");
```

This version is a fluent builder API: you construct documents in code. Loading an existing template and filling in placeholders is planned for a later release (see [Not in This Version](#not-in-this-version)).

---

## PDF

```csharp
using Transitio.Office;

new PdfDocumentBuilder()
    .AddPage(PdfPageSize.Letter, page =>
    {
        page.AddText("Invoice #1234", 72, 740, new PdfTextStyle { Font = PdfStandardFont.HelveticaBold, FontSize = 16 });

        page.AddParagraph(
            "Thank you for your business. Payment is due within 30 days of the invoice date.",
            72, 700, maxWidth: 400);

        page.AddTable(new PdfTableOptions
        {
            X = 72,
            Y = 650,
            ColumnWidths = new double[] { 300, 100 },
            Rows = new[]
            {
                new[] { "Item", "Price" },
                new[] { "Widget", "$9.99" },
            },
        });
    })
    .Save("invoice.pdf");
```

Coordinates are PDF-native: the origin is the page's **bottom-left** corner and Y increases upward. `AddParagraph` and `AddTable` return the Y coordinate immediately below what they drew, so you can chain manual vertical layout without recomputing heights.

Text is measured with real glyph widths (not a monospace guess) from the 12 non-symbol standard PDF fonts: Helvetica, Times and Courier, each in regular, bold, italic and bold-italic. No font embedding is ever needed.

> With hand-placed content, a paragraph or table that would run past the bottom of the page throws `InvalidOperationException` rather than silently clipping. Add a new page and continue, or use [automatic pagination](#automatic-pagination).

Each page's content stream is compressed with `/FlateDecode` (via the BCL's `ZLibStream`). Very small streams that wouldn't benefit are left uncompressed automatically.

`page.AddImage("logo.png", x, y, width, height)` places a PNG or JPEG (a `byte[]`/`Stream` overload is also available). JPEGs are embedded directly via `/DCTDecode` with no pixel decoding. PNGs are decoded once so transparent images get a proper `/SMask` soft mask. If `width`/`height` aren't given, pixel dimensions are interpreted at 96 DPI.

### Automatic pagination

`AddFlow` lays content out top to bottom inside the page margins and starts a new page whenever the next piece won't fit.

```csharp
new PdfDocumentBuilder()
    .AddFlow(flow =>
    {
        flow.AddParagraph("Annual report", new PdfTextStyle { Font = PdfStandardFont.HelveticaBold, FontSize = 22 });
        flow.AddParagraph(longText);              // wraps, and carries on across pages as needed
        flow.AddTable(new PdfFlowTableOptions
        {
            ColumnWidths = new double[] { 90, 250, 100 },
            Rows = rows,                          // rows continue onto the next page...
            HeaderRows = 1,                       // ...with the header row repeated on each one
        });
        flow.AddPageBreak();
        flow.AddImage("chart.png");               // scaled down (keeping proportions) if too big
    })
    .Save("report.pdf");
```

- `AddFlow(PdfPageSize, PdfMargins, ...)` sets page size and margins (default: Letter with one-inch margins)
- Flowed content and hand-placed `AddPage` pages can be mixed in one document
- Tables break between rows, never inside one, and a header always travels with at least one body row
- A single row (plus its repeated header) taller than a page, or a font too large for one line, throws `InvalidOperationException`

### Headers, footers and page numbers

```csharp
builder
    .SetHeader("Quarterly report", alignment: PdfTextAlignment.Right)
    .SetFooter("Page {page} of {pages}");
```

Text is drawn on every page, 36 points in from the top/bottom edge and inset an inch from the sides. `{page}` and `{pages}` become the page number and total page count. The default style is 10-point Helvetica; pass a `PdfTextStyle` to change it.

### Links and auto-sized tables

- `page.AddLink("Read the docs", x, y, "https://example.com")` draws underlined link-blue text with a clickable area over it
- `page.AddLinkArea(x, y, width, height, url)` makes any rectangle (an image, a table cell) clickable without drawing anything
- Only `http`, `https` and `mailto` URLs are accepted
- Setting `AutoRowHeight = true` on a `PdfTableOptions` wraps each cell's text to its column and grows every row to fit its tallest cell (`RowHeight` becomes the minimum). It is off by default, which keeps fixed-height, single-line cells

---

## Word

```csharp
using Transitio.Office;

new WordDocumentBuilder()
    .SetTitle("Contract")
    .AddParagraph("Service Agreement", o => o.SetBold().SetFontSize(18).SetAlignment(WordParagraphAlignment.Center))
    .AddParagraph(p => p
        .AddRun("This agreement is between ")
        .AddRun("Acme Corp", r => r.SetBold())
        .AddRun(" and the client."))
    .AddTable(2, t => t
        .AddRow("Term", "Value")
        .AddRow("Start date", "2026-01-01")
        .SetColumnWidths(150, 150))
    .Save("contract.docx");
```

`AddParagraph(string, ...)` covers the common case of one uniformly formatted paragraph. `AddParagraph(Action<WordParagraphBuilder>)` is the escape hatch for mixing formatting within a single paragraph.

`AddImage("logo.png", widthPoints, heightPoints)` adds a PNG or JPEG as its own paragraph (a `byte[]`/`Stream` overload is also available). The original file is embedded unmodified, so PNG transparency is preserved. If no size is given, it defaults to the image's pixel dimensions at 96 DPI.

### Headers, footers, lists, links and page breaks

```csharp
new WordDocumentBuilder()
    .SetHeader("Service Agreement - Confidential", o => o.SetItalic().SetAlignment(WordParagraphAlignment.Right))
    .SetFooter(f => f
        .SetAlignment(WordParagraphAlignment.Center)
        .AddRun("Page ").AddPageNumber().AddRun(" of ").AddPageCount())
    .AddBulletedList("Deliver on time", "Keep information confidential")
    .AddNumberedList("Invoice issued", "Client reviews", "Payment due")   // each numbered list restarts at 1
    .AddParagraph(p => p.AddRun("See ").AddHyperlink("our site", "https://example.com"))
    .AddPageBreak()
    .AddParagraph("This starts on a new page.")
    .Save("contract.docx");
```

- **Header/footer** — one paragraph shown on every page. Page numbers are Word fields, so Word fills in real values at layout time. Hyperlinks aren't supported inside a header or footer (throws `NotSupportedException`)
- **Lists** — `AddBulletedList` and `AddNumberedList` take the items directly. Use `AddParagraph` between them for headings
- **Hyperlinks** — shown blue and underlined unless you configure the run otherwise. Only `http`, `https` and `mailto` URLs are accepted

---

## Excel

```csharp
using Transitio.Office;

new ExcelWorkbookBuilder()
    .AddSheet("Summary", sheet => sheet
        .AddRow("Name", "Count", "Active")
        .AddRow("Widgets", 42, true)
        .AddRow("Gadgets", 7, false))
    .AddSheet("Detail", sheet => sheet
        .SetCell("A1", "Detail sheet")
        .SetCell(2, 1, 3.14))
    .Save("report.xlsx");
```

Row and column indices are 1-based throughout (row 1 is Excel's row 1, column 1 is column "A"). Cells can also be addressed with an A1-style string reference. `AddRow` appends at the next sequential row and leaves a cell blank for any `null` value.

### Dates

`SetCell(row, col, DateTime)`, and `DateTime`/`DateTimeOffset` values passed to `AddRow`, store a real Excel date shown as `yyyy-mm-dd` unless the cell has another number format. Excel's date system starts at 1900-01-01, so an earlier date throws `ArgumentOutOfRangeException` rather than writing a number Excel would display wrongly.

### Formatting, layout and formulas

```csharp
.AddSheet("Report", sheet => sheet
    .AddRow("Item", "Price", "Shipped")
    .AddRow("Widget", 9.99, new DateTime(2026, 1, 15))
    .SetStyle("A1:C1", s => s.SetBold().SetFill("#DDEBF7").SetBorders().SetHorizontalAlignment(ExcelHorizontalAlignment.Center))
    .SetStyle("B2:B10", s => s.SetNumberFormat("#,##0.00"))
    .SetColumnWidth(1, 24)                 // in characters
    .SetRowHeight(1, 28)                   // in points
    .MergeCells("A12:C12")
    .FreezePanes(rows: 1, columns: 0)      // keep the header row visible while scrolling
    .SetFormula("B11", "SUM(B2:B10)"))
```

- **Styling** is separate from values, so it also works on empty cells. Calling `SetStyle` again on the same cell adds to its style rather than replacing it, which is how a whole-row style and a single-cell override combine. A range may cover at most 100,000 cells per call
- **Merged ranges** must cover at least two cells and must not overlap
- **Excel's own limits** are checked up front rather than producing a file Excel offers to "repair": 32,767 characters per cell, 8,192 per formula, 255 per number-format string, and font sizes of 1 to 409
- **Formulas** are stored without a result. Excel calculates them on open. Viewers that don't calculate (some mobile or web previewers) show formula cells as empty

`sheet.AddImage("logo.png", row, column, widthPoints, heightPoints)` anchors a PNG or JPEG's top-left corner at the given 1-based cell (a `byte[]`/`Stream` overload is also available). If no size is given, it defaults to the image's pixel dimensions at 96 DPI.

---

## Text

- **Newlines** (`\n`, `\r\n`) are line breaks: a real break in Word, and a hard line break in PDF paragraphs and table cells (a blank line keeps its height). In Excel, a cell shows its line breaks once you also call `SetWrapText()` on it
- **Characters a format can't hold** never make a build fail. PDF text is limited to Latin-1, so other characters appear as `?` and control characters (tab, NUL, ...) as a space. In Word and Excel, characters XML cannot represent (control characters, broken surrogate pairs) are replaced with a space or U+FFFD

---

## Images

PNG and JPEG are supported across all three formats. The same image added more than once (by content, not reference) is embedded once and referenced repeatedly, so duplicates don't bloat file size.

A few less-common cases are intentionally out of scope for this version and throw `NotSupportedException`:

- **PNG** — indexed/palette color, 16-bit depth, and interlaced (Adam7) images
- **JPEG** — CMYK (4-component) images

---

## Dependencies

This package has **no dependencies** beyond the .NET base class library:

- Word and Excel are written as ZIP + XML packages using `System.IO.Compression.ZipArchive` and `System.Xml.Linq`
- PDF is a hand-written byte-level object/cross-reference structure, compressed via the BCL's `ZLibStream`

It's fully standalone — no dependency on Transitio.Mapper or the other Transitio packages, and no QuestPDF, PdfSharp, OpenXML SDK or ClosedXML.

---

## Not in This Version

Planned for later releases:

- **All formats** — template-based generation (load an existing `.pdf`/`.docx`/`.xlsx` and fill in placeholders); GIF/BMP/TIFF/SVG image support
- **PDF** — embedded/custom fonts and non-WinAnsi (Unicode/CID) text, encryption, links inside flowed content (use `AddLink` on a hand-placed page), auto-sized table *columns*, text alignment other than left in flowed content, and non-RGB color spaces
- **Word** — table of contents, named styles and headings (`word/styles.xml`; all formatting is inline), nested lists, hyperlinks inside headers/footers, different first-page/odd-even headers, section breaks, track changes/comments/bookmarks, and table cell merging
- **Excel** — charts, conditional formatting, named ranges, data validation, per-side border styles and colors, and cached formula results

---

## Documentation

- [Office](https://github.com/Transitio/Transitio/tree/main/docs/office.md) — `PdfDocumentBuilder`, `WordDocumentBuilder`, `ExcelWorkbookBuilder`, pagination, headers/footers, images, formulas

See the [Changelog](https://github.com/Transitio/Transitio/blob/main/CHANGELOG.md) for full release history.

---

## License

Licensed under the [MIT License](https://github.com/Transitio/Transitio/blob/main/LICENSE.txt).

---

## FAQ

**Does this depend on any third-party library?** No — it uses only the .NET base class library, so there is no license-threshold or dependency tree to worry about.

**Does this depend on Transitio.Mapper?** No — Transitio.Office is fully standalone and can be used independently of the rest of the Transitio family.

**Can I fill in an existing template?** Not yet. Template-based generation is planned for a later release.

**Why do formula cells look empty in my previewer?** Formulas are stored without a cached result, and Excel calculates them on open. Some mobile or web previewers don't calculate.

**Why do non-Latin characters show as `?` in my PDF?** PDF text is limited to Latin-1 in this version. Embedded fonts and Unicode text are planned.

**What frameworks are supported?** net8.0 and net10.0.

**Where do I report bugs or request features?** Open an issue on the [GitHub repo](https://github.com/Transitio/Transitio/issues).

---

*Part of the Transitio family — lightweight, dependency-light .NET libraries: [Transitio.Mapper](https://github.com/Transitio/Transitio/wiki/Transitio.Mapper) · [Transitio.Dependency](https://github.com/Transitio/Transitio/wiki/Transitio.Dependency) · [Transitio.Validation](https://github.com/Transitio/Transitio/wiki/Transitio.Validation) · [Transitio.Mediator](https://github.com/Transitio/Transitio/wiki/Transitio.Mediator) · [Transitio.Assertions](https://github.com/Transitio/Transitio/wiki/Transitio.Assertions) · [Transitio.Office](https://github.com/Transitio/Transitio/wiki/Transitio.Office).*

[Home](https://github.com/Transitio/Transitio/wiki/Home) · [MIT Licensed](https://github.com/Transitio/Transitio/blob/main/LICENSE.txt) · [NuGet](https://www.nuget.org/profiles/hstarkar87) · [GitHub](https://github.com/Transitio/Transitio) · [@TransitioNET](https://x.com/TransitioNET)
