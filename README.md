# valk-pdf

Pure-Valk PDF 1.4 generator with zero external dependencies. Supports standard Type1 typography and
embedded TrueType (`.ttf`) Unicode font subsetting (`Type0` / `CIDFontType2` + `/ToUnicode` +
`kern` kerning), rich inline text, justified layout, hyperlinks, named destinations, outline
bookmarks, sticky-note/highlight annotations, embedded file attachments, 2D graphics transforms,
clipping paths, linear/radial gradients, watermarks and background layers, flowing multi-page and
multi-column layouts, keep-together blocks, nested lists, code blocks, callouts, rich tables with
`colspan`/`rowspan`, and deduplicated JPEG / PNG / raw pixel image embedding with FlateDecode
compression via `valk.compress`.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-pdf
```

## Quick Start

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

    pdf.Table.new()
        .column("Item", 0.0, 3.0, pdf.TextAlign.left)
        .column("Qty", 50.0, 0.0, pdf.TextAlign.right)
        .column("Total", 80.0, 0.0, pdf.TextAlign.right)
        .border_style(pdf.TableBorderStyle.horizontal)
        .row(Array[String]{ "Consulting Services", "8 h", "€1,120.00" })
        .row(Array[String]{ "PDF Report Pipeline", "6 h", "€840.00" })
        .render(doc)

    doc.write_file("invoice.pdf") ! panic(E.message)
}
```

## Coordinate System & Units

All coordinates on `Page` use a **top-left origin** in PDF points (`1 pt = 1/72 inch`):

- `(0, 0)` is the top-left corner of the page.
- `x` increases to the right; `y` increases downward.
- For `page.text(x, y, ...)` and `page.text_wrapped(x, y, ...)`, `y` is the top edge of the line.
- Coordinates are automatically converted to PDF's bottom-up space when writing content streams.
- Unit conversion helpers: `pdf.mm(v)`, `pdf.cm(v)`, `pdf.inch(v)`.

## Simple vs High-Performance APIs

`valk-pdf` provides both ergonomic high-level APIs and safe zero-allocation / streaming counterparts:

| Task | Simple / Ergonomic API | High-Performance / Zero-Copy API |
|---|---|---|
| Serialize PDF | `doc.to_bytes()`, `doc.write_file(path)` | `doc.write_into(writer)` (true streaming), `doc.write_to_buffer(buf)` (reusable `ByteBuffer`) |
| Measure text | `pdf.measure_text(s, font, size)` | `pdf.measure_text_bytes(slice, font, size)` / `font_ref.measure_text_bytes(slice, size)` |
| WinAnsi encode | `pdf.encode_win_ansi(s)` | `pdf.encode_win_ansi_in(slice, out_buf)` |
| Word wrap | `pdf.wrap_text(s, width, font, size)` | `pdf.LineWrapper` (0-alloc streaming), `pdf.wrap_text_ranges_in(slice, ..., out)` |
| Draw text | `page.text(x, y, s, style)` | `page.text_bytes(x, y, slice, style)`, `page.text_aligned_bytes(...)`, `page.text_justified_bytes(...)` |
| Vector paths | `pdf.Path.new()...` | Reuse one `Path` with `path.clear()`; `rounded_rect`, `circle`, `ellipse` emit directly without allocating |

## Features

- **Document & Pages**: `PageSize.a3()`, `a4()`, `a5()`, `a6()`, `b4()`, `b5()`, `letter()`,
  `legal()`, `tabloid()`, `executive()`, `custom(w, h)`, `.landscape()`, `.portrait()`, page
  rotation (`/Rotate` 0/90/180/270), margins, metadata (`/Info` with ASCII or UTF-16BE Unicode,
  `producer`, `creation_date`, `mod_date`), `PageMode`, deterministic trailer `/ID`, zero-clone
  background/watermark underlays (`background`, `watermark_text`, `page.watermark`) and
  header/footer overlay streams (placeholder templates `{page}`/`{pages}` or custom closures),
  and toggleable FlateDecode (`zlib`) compression.
- **Typography & Unicode**: All 14 standard PDF Type1 fonts with `@shared` Adobe AFM glyph widths
  (including proportional `Symbol` and `ZapfDingbats` tables), `FontFamily` helpers,
  `font_ascent`/`font_descent`/`font_cap_height`, pure-Valk TrueType (`.ttf`) Unicode embedding
  with automatic **font subsetting** (`subset_fonts`, including recursive composite glyph closure
  and `ABCDEF+` subset prefixes), Format 0 `kern` kerning (`TJ`), `cmap` Format 4/12/6/0,
  `/ToUnicode` CMap, `TextAlign.justify` (`Tw` / `TJ`), `opacity`, `underline`, `strikethrough`,
  `char_spacing` (`Tc`), and inline rich-text `Span`s (`plain`, `bold`, `italic`, `code` with
  background pills, `link`, `page_link`, `dest_link`).
- **Navigation, Annotations & Attachments**: Clickable URI link annotations (`page.link`),
  internal page-jump links (`page.page_link`), named destinations with forward references
  (`doc.add_destination`, `page.dest_link`), hierarchical PDF outlines/bookmarks (`doc.bookmark`,
  `auto_bookmarks`), sticky-note (`page.note`) and highlight (`page.highlight`) annotations, and
  embedded file attachments (`doc.attach_file`, `doc.attach_file_path`).
- **Vector Drawing, Gradients & Transforms**: `Color.rgb`, `hex`, `hex_str`, native DeviceCMYK
  (`cmyk`), native DeviceGray (`gray`), named helpers; `line`, `rect`, `filled_rect`,
  `stroked_rect`, `rounded_rect`, `circle`, `ellipse`, `polygon`, `polyline`, reusable `Path`
  (`move_to`, `line_to`, `curve_to`, `quad_to`, `arc`, `rect`, `rounded_rect`, `circle`, `ellipse`,
  `close`, `clear`), even-odd fill (`even_odd: true`), dash patterns, miter limit, `/ExtGState`
  opacity, linear & radial gradients (`LinearGradient`, `RadialGradient` with Type 2/3 PDF shading
  functions), 2D transforms (`save`, `restore`, `translate`, `scale`, `rotate`, `transform`), and
  clipping (`clip_rect`, `clip_path`).
- **Flow, Lists, Callouts, Code Blocks & Tables**: Automatic page-breaking `heading`, `paragraph`,
  `rich_paragraph`, `list`, `nested_list`, `code_block` (with title & line numbers), `callout` /
  `callout_rich` (`info`/`tip`/`warning`/`danger` presets), `keep_together`, multi-column flow
  (`begin_columns` / `next_column` / `end_columns`), `spacer`, `hr`, `image`, `image_fit`,
  `image_cover`, and fluent `Table` builder with fixed, percentage (`column_percent`), auto
  (`column_auto`), and proportional column widths, `TableBorderStyle` (`full`/`horizontal`/`outer`/`none`),
  `VerticalAlign` (`top`/`middle`/`bottom`), per-cell `Cell` overrides (`colspan`, `rowspan`,
  `align`, `valign`, `bg`, `style`), oversized row splitting across pages, and auto-repeating headers.
- **Image Embedding**: Automatic content-based image deduplication across embeds & pages, format
  auto-detection (`embed_image` / `embed_image_file`), direct JPEG embedding (`DCTDecode`, parses
  `SOF0`/`SOF1`/`SOF2` and Adobe APP14 CMYK `/Decode`), pure-Valk PNG embedding (`embed_png` /
  `embed_png_file` supporting Grayscale, RGB, RGBA, Grayscale+Alpha, Indexed Palette + `tRNS`, all
  5 scanline filters, 1/2/4/8/16-bit depths, and Adam7 interlacing with strict CRC32 and zip-bomb
  limits), and raw 8-bit pixel embedding with automatic `/SMask` transparency and checked limits.

## Development

`make test` runs the test suite, `make lint` checks the sources with `--deny-warnings`,
`make example` generates a sample invoice PDF, and `make docs` regenerates the API docs.

## License

[MIT](LICENSE).
