# valk-pdf

Generate crisp, production-ready PDF 1.4 documents in pure Valk — TrueType Unicode fonts, vector graphics, gradients, multi-page tables, images, and flowing layouts with zero external dependencies.

**[Documentation](https://0xlorenz.github.io/valk-pdf/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-pdf/tutorial.html) · [Examples](https://0xlorenz.github.io/valk-pdf/gallery.html) · [API Reference](docs/api.md)**

![valk-pdf rendered invoice preview](site/images/step-05-invoice.png)

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-pdf
```

## Quick start

```rust
use pdf

fn main() {
    let doc = pdf.Document.new(pdf.DocumentOptions {
        page_size: pdf.PageSize.a4()
        margins: pdf.Margins.uniform(pdf.mm(18.0))
        footer_height: 20.0
        footer_text: "Page {page} of {pages}"
        auto_bookmarks: true
        metadata: pdf.Metadata {
            title: "Invoice #2026-042"
            author: "Acme Studio"
        }
    })

    doc.heading("Invoice #2026-042", 1)
    doc.rich_paragraph(Array[pdf.Span]{
        pdf.Span.plain("Thank you for your business — visit "),
        pdf.Span.link("acme.example", "https://acme.example"),
        pdf.Span.plain(" for full billing details.")
    })

    let tbl = pdf.Table.new()
    tbl.column("Item", 0.0, 3.0, pdf.TextAlign.left)
    tbl.column("Qty", 50.0, 0.0, pdf.TextAlign.right)
    tbl.column("Total", 80.0, 0.0, pdf.TextAlign.right)
    tbl.border_style(pdf.TableBorderStyle.horizontal)
    tbl.row(Array[String]{ "Consulting Services", "8 h", "€1,120.00" })
    tbl.row(Array[String]{ "PDF Report Pipeline", "6 h", "€840.00" })
    tbl.render(doc)

    doc.write_file("invoice.pdf") ! panic(E.message)
}
```

Want to build the full invoice PDF above from scratch? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-pdf/tutorial.html)**.

## Highlights

- **Typography & Unicode TrueType** — All 14 standard PDF Type1 fonts plus pure-Valk `.ttf` embedding (`Type0` / `CIDFontType2` + `/ToUnicode` CMap), automatic **font subsetting**, `kern` kerning, justification, and rich inline `Span`s (`bold`, `italic`, `code` pills, clickable links).
- **Flowing multi-page & multi-column layouts** — Top-left point coordinates (`mm`, `cm`, `inch`), automatic pagination, `heading`, `paragraph`, `nested_list`, `code_block`, `callout` presets, `keep_together`, `begin_columns` / `end_columns`, headers, footers, and watermarks.
- **Rich tables** — Fluent `Table` builder with fixed, percentage, auto, and proportional columns, zebra striping, `colspan`/`rowspan`, custom cell styles, oversized-row splitting, and repeating headers across pages.
- **Vector graphics & gradients** — Lines, dashes, rounded rectangles, circles, ellipses, polygons, reusable Bezier `Path`s, `LinearGradient` / `RadialGradient` shading, `/ExtGState` opacity, clipping, 2D transforms, and native RGB/CMYK/Gray color spaces.
- **Deduplicated image embedding** — Direct JPEG (`DCTDecode`), pure-Valk PNG (all color types, bit depths & Adam7 with `/SMask` alpha), and raw 8-bit pixel buffers with automatic content-based deduplication.
- **Navigation, annotations & streaming** — Clickable URI/page/named-destination links, outline bookmarks, sticky notes, highlights, embedded file attachments, FlateDecode compression, and true streaming via `write_into(writer)`.

<details>
<summary><strong>Simple vs. High-Performance APIs</strong></summary>

`valk-pdf` provides both ergonomic high-level APIs and safe zero-allocation / streaming counterparts:

| Task | Simple / Ergonomic API | High-Performance / Zero-Copy API |
| :--- | :--- | :--- |
| Serialize PDF | `doc.to_bytes()`, `doc.write_file(path)` | `doc.write_into(writer)` (true streaming), `doc.write_to_buffer(buf)` (reusable `ByteBuffer`) |
| Measure text | `pdf.measure_text(s, font, size)` | `pdf.measure_text_bytes(slice, font, size)` / `font_ref.measure_text_bytes(slice, size)` |
| WinAnsi encode | `pdf.encode_win_ansi(s)` | `pdf.encode_win_ansi_in(slice, out_buf)` |
| Word wrap | `pdf.wrap_text(s, width, font, size)` | `pdf.LineWrapper` (0-alloc streaming), `pdf.wrap_text_ranges_in(slice, ..., out)` |
| Draw text | `page.text(x, y, s, style)` | `page.text_bytes(x, y, slice, style)`, `page.text_aligned_bytes(...)`, `page.text_justified_bytes(...)` |
| Vector paths | `pdf.Path.new()` | Reuse one `Path` with `path.clear()`; `rounded_rect`, `circle`, `ellipse` emit directly without allocating |

</details>

## Development

```sh
make test         # Run the test suite
make lint         # Lint with --deny-warnings
make example      # Generate the sample invoice PDF
make docs         # Regenerate docs/api.md and docs/api-full.md
make site-images  # Regenerate tutorial & gallery PNG screenshots from real PDFs
make site-serve   # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
