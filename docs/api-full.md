
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// The 14 standard PDF Type1 fonts built into every PDF viewer.
+ enum Font : uint { helvetica (0), helvetica_bold (1), helvetica_oblique (2), helvetica_bold_oblique (3), times_roman (4), times_bold (5), times_italic (6), times_bold_italic (7), courier (8), courier_bold (9), courier_oblique (10), courier_bold_oblique (11), symbol (12), zapf_dingbats (13) }
// Optional PDF viewer `/PageMode` specifying what panel opens with the document.
+ enum PageMode { none, use_outlines, use_thumbs, full_screen, use_attachments }
// Border rendering preset for `TableOptions.border_style`.
+ enum TableBorderStyle { full, horizontal, outer, none }
// Horizontal alignment for text and table cells.
+ enum TextAlign { left, center, right, justify }
// Vertical text alignment within table cells.
+ enum VerticalAlign { top, middle, bottom }
```

### Font

The 14 standard PDF Type1 fonts built into every PDF viewer.

### PageMode

Optional PDF viewer `/PageMode` specifying what panel opens with the document.

### TableBorderStyle

Border rendering preset for `TableOptions.border_style`.

### TextAlign

Horizontal alignment for text and table cells.

### VerticalAlign

Vertical text alignment within table cells.

## Functions for 'main'

```js
// Converts centimeters to PDF points (`1 in = 2.54 cm = 72 pt`).
+ fn cm(value: float) float
// Encodes a UTF-8 string into WinAnsiEncoding (Windows-1252) bytes for PDF Type1 fonts.
+ fn encode_win_ansi(text: String) String
// Appends WinAnsiEncoding (Windows-1252) bytes for UTF-8 `text` directly into `out`.
+ fn encode_win_ansi_in(text: local &[u8], out: ByteBuffer) uint
// Returns the typographic ascent (distance above the baseline) in points for `font` at `size`.
+ fn font_ascent(font: Font, size: float) float
// Returns the capital letter height in points for `font` at `size`.
+ fn font_cap_height(font: Font, size: float) float
// Returns the typographic descent (negative distance below the baseline) in points for `font` at `size`.
+ fn font_descent(font: Font, size: float) float
// Returns the PostScript `/BaseFont` name of `font`.
+ fn font_pdf_name(font: Font) String
// Converts inches to PDF points (`1 in = 72 pt`).
+ fn inch(value: float) float
// Measures the rendered width of `text` in points when drawn with `font` at `size` points.
+ fn measure_text(text: String, font: Font, size: float) float
// Measures the rendered width of UTF-8 `text` bytes in points with zero allocations.
+ fn measure_text_bytes(text: local &[u8], font: Font, size: float) float
// Measures the rendered width of `text` using all fields of `style` (including `custom_font` and `char_spacing`).
+ fn measure_text_style(text: String, style: TextStyle) float
// Measures the rendered width of UTF-8 `text` bytes using all fields of `style` (including `custom_font` and `char_spacing`).
+ fn measure_text_style_bytes(text: local &[u8], style: TextStyle) float
// Converts millimeters to PDF points (`1 in = 25.4 mm = 72 pt`).
+ fn mm(value: float) float
// Splits `text` into lines that fit within `max_width` points when rendered with `font` at `size`.
+ fn wrap_text(text: String, max_width: float, font: Font, size: float) Array[String]
// Wraps UTF-8 `text` bytes into zero-copy `TextRange` slices within `max_width` points.
+ fn wrap_text_ranges(text: local &[u8], max_width: float, font: Font, size: float) Array[TextRange]
// Wraps UTF-8 `text` bytes into `TextRange` entries appended into caller-owned `out`.
+ fn wrap_text_ranges_in(text: local &[u8], max_width: float, font: Font, size: float, out: Array[TextRange], custom_font: ?FontRef (null), char_spacing: float (0.0)) void
// Splits `text` into lines that fit within `max_width` points using all fields of `style`.
+ fn wrap_text_style(text: String, max_width: float, style: TextStyle) Array[String]
```

### cm

Converts centimeters to PDF points (`1 in = 2.54 cm = 72 pt`).

### encode_win_ansi

Encodes a UTF-8 string into WinAnsiEncoding (Windows-1252) bytes for PDF Type1 fonts.

Supports ASCII, Latin-1 Supplement (`U+00A0`..`U+00FF`), and common typographic symbols
(`€`, `—`, `–`, `“`, `”`, `‘`, `’`, `•`, `…`, `™`, `Š`, `Œ`, `Ž`, `Ÿ`, etc.). Unmapped
codepoints are replaced with `?`.

### encode_win_ansi_in

Appends WinAnsiEncoding (Windows-1252) bytes for UTF-8 `text` directly into `out`.

Returns the number of bytes written into `out`. Unmapped or malformed UTF-8 sequences
are written as `?`.

### font_ascent

Returns the typographic ascent (distance above the baseline) in points for `font` at `size`.

### font_cap_height

Returns the capital letter height in points for `font` at `size`.

### font_descent

Returns the typographic descent (negative distance below the baseline) in points for `font` at `size`.

### font_pdf_name

Returns the PostScript `/BaseFont` name of `font`.

### inch

Converts inches to PDF points (`1 in = 72 pt`).

### measure_text

Measures the rendered width of `text` in points when drawn with `font` at `size` points.

### measure_text_bytes

Measures the rendered width of UTF-8 `text` bytes in points with zero allocations.

### measure_text_style

Measures the rendered width of `text` using all fields of `style`
(including `custom_font` and `char_spacing`).

### measure_text_style_bytes

Measures the rendered width of UTF-8 `text` bytes using all fields of `style`
(including `custom_font` and `char_spacing`).

### mm

Converts millimeters to PDF points (`1 in = 25.4 mm = 72 pt`).

### wrap_text

Splits `text` into lines that fit within `max_width` points when rendered with `font` at `size`.

Explicit `\n` (and `\r\n`) breaks are preserved. Words wider than `max_width` are split across
lines by UTF-8 character so text never overflows its container.

### wrap_text_ranges

Wraps UTF-8 `text` bytes into zero-copy `TextRange` slices within `max_width` points.

### wrap_text_ranges_in

Wraps UTF-8 `text` bytes into `TextRange` entries appended into caller-owned `out`.

Clears `out` before populating so callers can reuse `out` across calls with minimal allocations.

### wrap_text_style

Splits `text` into lines that fit within `max_width` points using all fields of `style`.

## Classes for 'main'

```js
// Configuration for styled callout / notice boxes (`Document.callout`, `Document.callout_rich`).
+ struct CalloutOptions {
    // Accent vertical bar color on the left edge (`null` disables accent bar).
    + accent_color: ?Color
    // Width of the left accent bar in points.
    + accent_width: float
    // Background fill color.
    + bg_color: Color
    // Text style for the body paragraph.
    + body_style: TextStyle
    // Optional outer border color (`null` for no outer border).
    + border_color: ?Color
    // Corner radius in points.
    + border_radius: float
    // Horizontal inner padding in points.
    + padding_x: float
    // Vertical inner padding in points.
    + padding_y: float
    // Extra vertical spacing added below the callout in points.
    + space_after: float
    // Text style for the optional callout title.
    + title_style: TextStyle

    // Red danger/error callout preset.
    + static fn danger() CalloutOptions
    // Blue info callout preset.
    + static fn info() CalloutOptions
    // Green tip/success callout preset.
    + static fn tip() CalloutOptions
    // Amber warning callout preset.
    + static fn warning() CalloutOptions
}
```

### CalloutOptions

Configuration for styled callout / notice boxes (`Document.callout`, `Document.callout_rich`).

#### accent_color

Accent vertical bar color on the left edge (`null` disables accent bar).

#### accent_width

Width of the left accent bar in points.

#### bg_color

Background fill color.

#### body_style

Text style for the body paragraph.

#### border_color

Optional outer border color (`null` for no outer border).

#### border_radius

Corner radius in points.

#### padding_x

Horizontal inner padding in points.

#### padding_y

Vertical inner padding in points.

#### space_after

Extra vertical spacing added below the callout in points.

#### title_style

Text style for the optional callout title.

#### danger

Red danger/error callout preset.

#### info

Blue info callout preset.

#### tip

Green tip/success callout preset.

#### warning

Amber warning callout preset.

```js
// Per-cell specification with optional alignment, column/row span, text style, and background override.
+ struct Cell {
    // Optional alignment override (`null` inherits column alignment).
    + align: ?TextAlign
    // Optional background fill override (`null` inherits row background).
    + bg: ?Color
    // Number of columns spanned by this cell (`1` = normal single cell).
    + colspan: uint
    // Number of rows spanned by this cell (`1` = normal single cell).
    + rowspan: uint
    // Optional text style override (`null` inherits table `cell_style`).
    + style: ?TextStyle
    // Cell text content.
    + text: String
    // Optional vertical alignment override (`null` inherits `TableOptions.cell_valign`).
    + valign: ?VerticalAlign

    // Creates a `Cell` with optional overrides.
    + static fn new(text: String, align: ?TextAlign (null), colspan: uint (1), style: ?TextStyle (null), bg: ?Color (null), rowspan: uint (1), valign: ?VerticalAlign (null)) Cell
}
```

### Cell

Per-cell specification with optional alignment, column/row span, text style, and background override.

#### align

Optional alignment override (`null` inherits column alignment).

#### bg

Optional background fill override (`null` inherits row background).

#### colspan

Number of columns spanned by this cell (`1` = normal single cell).

#### rowspan

Number of rows spanned by this cell (`1` = normal single cell).

#### style

Optional text style override (`null` inherits table `cell_style`).

#### text

Cell text content.

#### valign

Optional vertical alignment override (`null` inherits `TableOptions.cell_valign`).

#### new

Creates a `Cell` with optional overrides.

```js
// Configuration for styled monospace code blocks (`Document.code_block`).
+ struct CodeBlockOptions {
    // Background fill color (`null` for transparent).
    + bg_color: ?Color
    // Border stroke color (`null` disables border).
    + border_color: ?Color
    // Corner radius in points.
    + border_radius: float
    // Border width in points.
    + border_width: float
    // Color for line numbers when `line_numbers` is `true`.
    + line_number_color: Color
    // Displays right-aligned 1-based line numbers in a left gutter.
    + line_numbers: bool
    // Horizontal inner padding in points.
    + padding_x: float
    // Vertical inner padding in points.
    + padding_y: float
    // Extra vertical spacing added below the code block in points.
    + space_after: float
    // Code text style (defaults to 9pt Courier).
    + style: TextStyle
    // Optional header title/language label rendered above the code block.
    + title: String
}
```

### CodeBlockOptions

Configuration for styled monospace code blocks (`Document.code_block`).

#### bg_color

Background fill color (`null` for transparent).

#### border_color

Border stroke color (`null` disables border).

#### border_radius

Corner radius in points.

#### border_width

Border width in points.

#### line_number_color

Color for line numbers when `line_numbers` is `true`.

#### line_numbers

Displays right-aligned 1-based line numbers in a left gutter.

#### padding_x

Horizontal inner padding in points.

#### padding_y

Vertical inner padding in points.

#### space_after

Extra vertical spacing added below the code block in points.

#### style

Code text style (defaults to 9pt Courier).

#### title

Optional header title/language label rendered above the code block.

```js
// A PDF color in DeviceRGB (`0.0..1.0`), DeviceCMYK (`0.0..1.0`), or DeviceGray (`0.0..1.0`).
+ struct Color {
    // Blue channel (`0.0..1.0`).
    + b: float
    // Cyan channel (`0.0..1.0`) when `is_cmyk` is `true`.
    + c: float
    // Green channel (`0.0..1.0`).
    + g: float
    // When `true`, PDF drawing emits native DeviceCMYK (`k`/`K`) operators instead of DeviceRGB.
    + is_cmyk: bool
    // When `true`, PDF drawing emits native DeviceGray (`g`/`G`) operators instead of DeviceRGB.
    + is_gray: bool
    // Key (black) channel (`0.0..1.0`) when `is_cmyk` is `true`.
    + k: float
    // Magenta channel (`0.0..1.0`) when `is_cmyk` is `true`.
    + m: float
    // Red channel (`0.0..1.0`).
    + r: float
    // Yellow channel (`0.0..1.0`) when `is_cmyk` is `true`.
    + y: float

    // Solid black (`#000000`).
    + static fn black() Color
    // Blue (`#2563EB`).
    + static fn blue() Color
    // Creates a native DeviceCMYK color with channels clamped to `0.0..1.0`.
    + static fn cmyk(c: float, m: float, y: float, k: float) Color
    // Dark gray (`#333333`).
    + static fn dark_gray() Color
    // Creates a native DeviceGray color from `0.0` (black) to `1.0` (white).
    + static fn gray(v: float) Color
    // Green (`#16A34A`).
    + static fn green() Color
    // Creates a color from a 24-bit `0xRRGGBB` value.
    + static fn hex(value: u32) Color
    // Parses a CSS-style hex color string (`"#RRGGBB"`, `"RRGGBB"`, `"#RGB"`, or `"RGB"`).
    + static fn hex_str(hex: String) Color !Error
    // Light gray (`#E5E7EB`).
    + static fn light_gray() Color
    // Red (`#DC2626`).
    + static fn red() Color
    // Creates a color from 8-bit RGB channels (`0..255`).
    + static fn rgb(r: u8, g: u8, b: u8) Color
    // Creates a color from normalized floating-point RGB channels (`0.0..1.0`).
    + static fn rgb_f(r: float, g: float, b: float) Color
    // Solid white (`#FFFFFF`).
    + static fn white() Color
}
```

### Color

A PDF color in DeviceRGB (`0.0..1.0`), DeviceCMYK (`0.0..1.0`), or DeviceGray (`0.0..1.0`).

#### b

Blue channel (`0.0..1.0`).

#### c

Cyan channel (`0.0..1.0`) when `is_cmyk` is `true`.

#### g

Green channel (`0.0..1.0`).

#### is_cmyk

When `true`, PDF drawing emits native DeviceCMYK (`k`/`K`) operators instead of DeviceRGB.

#### is_gray

When `true`, PDF drawing emits native DeviceGray (`g`/`G`) operators instead of DeviceRGB.

#### k

Key (black) channel (`0.0..1.0`) when `is_cmyk` is `true`.

#### m

Magenta channel (`0.0..1.0`) when `is_cmyk` is `true`.

#### r

Red channel (`0.0..1.0`).

#### y

Yellow channel (`0.0..1.0`) when `is_cmyk` is `true`.

#### black

Solid black (`#000000`).

#### blue

Blue (`#2563EB`).

#### cmyk

Creates a native DeviceCMYK color with channels clamped to `0.0..1.0`.

Also populates approximate `r`, `g`, `b` channels for inspection.

#### dark_gray

Dark gray (`#333333`).

#### gray

Creates a native DeviceGray color from `0.0` (black) to `1.0` (white).

Also populates `r`, `g`, `b` channels with the gray level for inspection.

#### green

Green (`#16A34A`).

#### hex

Creates a color from a 24-bit `0xRRGGBB` value.

#### hex_str

Parses a CSS-style hex color string (`"#RRGGBB"`, `"RRGGBB"`, `"#RGB"`, or `"RGB"`).

Throws `Error.invalid_argument` if the string is not a valid 3- or 6-digit hex color.

#### light_gray

Light gray (`#E5E7EB`).

#### red

Red (`#DC2626`).

#### rgb

Creates a color from 8-bit RGB channels (`0..255`).

#### rgb_f

Creates a color from normalized floating-point RGB channels (`0.0..1.0`).

#### white

Solid white (`#FFFFFF`).

```js
// A color stop along a linear or radial gradient (`offset` in `0.0..1.0`).
+ struct ColorStop {
    // Color at this stop.
    + color: Color
    // Position along the gradient from `0.0` (start) to `1.0` (end).
    + offset: float

    // Creates a gradient `ColorStop`.
    + static fn new(offset: float, color: Color) ColorStop
}
```

### ColorStop

A color stop along a linear or radial gradient (`offset` in `0.0..1.0`).

#### color

Color at this stop.

#### offset

Position along the gradient from `0.0` (start) to `1.0` (end).

#### new

Creates a gradient `ColorStop`.

```js
// Specification for a single table column.
+ struct Column {
    // Horizontal text alignment for cells (and header) in this column.
    + align: TextAlign
    // Automatically sizes the column to fit its longest header/cell text.
    + auto_width: bool
    // Column header label.
    + header: String
    // Percentage of total table width (`0.0..100.0`; `0.0` disables percentage sizing).
    + percent: float
    // Relative proportional share when `width <= 0.0`, `percent <= 0.0`, and `auto_width == false`.
    + weight: float
    // Fixed width in points (`0.0` means percentage, auto, or proportional via `weight`).
    + width: float
}
```

### Column

Specification for a single table column.

Width resolution priority:
1. Fixed width in points when `width > 0.0`
2. Percentage of total table width when `percent > 0.0`
3. Content-fitted width when `auto_width == true`
4. Remaining width shared proportionally via `weight`

#### align

Horizontal text alignment for cells (and header) in this column.

#### auto_width

Automatically sizes the column to fit its longest header/cell text.

#### header

Column header label.

#### percent

Percentage of total table width (`0.0..100.0`; `0.0` disables percentage sizing).

#### weight

Relative proportional share when `width <= 0.0`, `percent <= 0.0`, and `auto_width == false`.

#### width

Fixed width in points (`0.0` means percentage, auto, or proportional via `weight`).

```js
// A PDF 1.4 document supporting both direct page drawing and flowing multi-page layout.
+ class Document {
    // When `true`, `Document.heading()` automatically registers outline bookmarks.
    + auto_bookmarks: bool
    // Optional custom background callback rendered behind every page `(page, page_num, total_pages)`.
    + background: ?fn(Page, uint, uint)()
    // Controls FlateDecode (zlib) stream compression.
    + compress: bool
    // Current vertical flow cursor (top-down from the top of the current page).
    + cursor_y: float
    // Optional custom footer callback `(page, page_num, total_pages)`.
    + footer: ?fn(Page, uint, uint)()
    // Reserved footer height in points.
    + footer_height: float
    // Optional simple footer text (supports `{page}` and `{pages}`).
    + footer_text: String
    // Optional custom header callback `(page, page_num, total_pages)`.
    + header: ?fn(Page, uint, uint)()
    // Style for `header_text` and `footer_text`.
    + header_footer_style: TextStyle
    // Reserved header height in points.
    + header_height: float
    // Optional simple header text (supports `{page}` and `{pages}`).
    + header_text: String
    // Page margins used by flow helpers.
    + margins: Margins
    // PDF `/Info` metadata fields.
    + metadata: Metadata
    // Optional PDF viewer `/PageMode`.
    + page_mode: PageMode
    // Default page size for new pages.
    + page_size: PageSize
    // All pages currently in the document.
    ~ pages: Array[Page]
    // Controls TrueType font subsetting when serializing embedded `.ttf` fonts.
    + subset_fonts: bool
    // Styling options for `watermark_text`.
    + watermark_options: WatermarkOptions
    // Optional diagonal watermark text rendered behind every page.
    + watermark_text: String

    // Registers a named destination (`/Names /Dests`) that `Page.dest_link` or `Span.dest_link` can jump to from anywhere in the document (including forward references).
    + fn add_destination(name: String, page_num: ?uint (null), y: ?float (null)) void
    // Appends a new page using `size` (or the document's default `page_size`) and optional clockwise `rotation` (`0`, `90`, `180`, or `270`), resetting `cursor_y`.
    + fn add_page(size: ?PageSize (null), rotation: uint (0)) Page
    // Embeds an arbitrary file attachment into the PDF (`/Names /EmbeddedFiles`).
    + fn attach_file(name: String, data: local &[u8], mime_type: String ("application/octet-stream"), description: String ("")) void !Error
    // Reads a file from `path` and embeds it as a PDF attachment (`/Names /EmbeddedFiles`).
    + fn attach_file_path(path: String, name: ?String (null), mime_type: String ("application/octet-stream"), description: String ("")) void !Error
    // Starts a multi-column flow region with `count` equal-width columns separated by `gap` points.
    + fn begin_columns(count: uint, gap: float (16.0)) void
    // Adds an entry to the PDF document outline (`/Outlines` bookmarks tree).
    + fn bookmark(title: String, level: uint (1), page_num: ?uint (null), y: ?float (null)) void
    // Renders a styled callout / notice box with an optional title, left accent bar, and wrapped body.
    + fn callout(body: String, title: String (""), options: CalloutOptions (CalloutOptions{})) void
    // Renders a styled callout / notice box containing rich inline `spans`.
    + fn callout_rich(spans: Array[Span], title: String (""), options: CalloutOptions (CalloutOptions{}), align: TextAlign (TextAlign.left), line_height: float (1.35)) void
    // Renders a styled monospace code block with background, border, optional title header, optional line numbers, preserved indentation, and automatic multi-page splitting.
    + fn code_block(code: String, options: CodeBlockOptions (CodeBlockOptions{})) void
    // Bottom y coordinate of the flow content area (above bottom margin and footer).
    + fn content_bottom() float
    // Left x coordinate of the active flow content area (or active column in multi-column mode).
    + fn content_left() float
    // Top y coordinate of the flow content area (below top margin and header).
    + fn content_top() float
    // Usable content width of the current page (or active column in multi-column mode).
    + fn content_width() float
    // Returns the active (last) page, creating the first page automatically if none exist yet.
    + fn current_page() Page
    // Embeds a TrueType (`.ttf`) font for full Unicode rendering (Type0 / CIDFontType2 / Identity-H) with `/ToUnicode` CMap support for copy/paste and text search.
    + fn embed_font(ttf: local &[u8]) FontRef !Error
    // Reads a TrueType (`.ttf`) font file from `path` and embeds it into the document.
    + fn embed_font_file(path: String) FontRef !Error
    // Auto-detects JPEG or PNG format from magic bytes and embeds the image.
    + fn embed_image(data: local &[u8]) ImageRef !Error
    // Reads a JPEG or PNG image from `path` (auto-detected) and embeds it into the document.
    + fn embed_image_file(path: String) ImageRef !Error
    // Embeds a JPEG image directly via `DCTDecode` without re-encoding (deduplicated automatically).
    + fn embed_jpeg(data: local &[u8]) ImageRef !Error
    // Reads a JPEG image from `path` and embeds it via `DCTDecode`.
    + fn embed_jpeg_file(path: String) ImageRef !Error
    // Embeds raw 8-bit pixel bytes (`channels` = `1` Grayscale, `3` RGB, or `4` RGBA with `/SMask`).
    + fn embed_pixels(width: uint, height: uint, channels: u8, pixels: local &[u8]) ImageRef !Error
    // Decodes and embeds a PNG image (Grayscale, RGB, RGBA, Grayscale+Alpha, Indexed Palette) using FlateDecode with automatic `/SMask` transparency (deduplicated automatically).
    + fn embed_png(data: local &[u8]) ImageRef !Error
    // Reads a PNG image from `path` and embeds it into the document.
    + fn embed_png_file(path: String) ImageRef !Error
    // Exits multi-column mode and advances `cursor_y` past the tallest column drawn.
    + fn end_columns() void
    // Ensures at least `height` points remain in the current column/page, advancing if needed.
    + fn ensure_space(height: float) Page
    // Adds a heading at `level` (`1` = largest, `2`, `3`, `4`+) and advances the flow cursor.
    + fn heading(text: String, level: uint (1), color: ?Color (null), align: TextAlign (TextAlign.left), bookmark: ?bool (null)) void
    // Draws a horizontal rule across the content width and advances the flow cursor.
    + fn hr(color: Color (Color.hex(0xCBD5E1)), thickness: float (0.75), space_before: float (6.0), space_after: float (6.0)) void
    // Places an embedded image in the document flow with automatic page breaking and alignment.
    + fn image(img: ImageRef, width: float, height: float, align: TextAlign (TextAlign.left), space_after: float (8.0), opacity: float (1.0)) void
    // Places an embedded image scaled proportionally to cover `(width, height)` cleanly (cropped) in the document flow with automatic page breaking and alignment.
    + fn image_cover(img: ImageRef, width: float, height: float, align: TextAlign (TextAlign.left), space_after: float (8.0), opacity: float (1.0)) void
    // Places an embedded image scaled proportionally to fit within `(max_width, max_height)` in the document flow with automatic page breaking and alignment.
    + fn image_fit(img: ImageRef, max_width: float, max_height: float, align: TextAlign (TextAlign.left), space_after: float (8.0), opacity: float (1.0)) void
    // Executes `draw(doc)` as a keep-together block: if the block spills across a page or column break and did not start at the top of the current column/page, rolls back and retries on a fresh column/page so the block stays intact when it fits within one page.
    + fn keep_together(draw: local fn(Document)()) void
    // Flows a bulleted (`ordered: false`) or numbered (`ordered: true`) list with hanging indent and automatic page breaking.
    + fn list(items: Array[String], ordered: bool (false), style: TextStyle (TextStyle{}), indent: float (18.0), item_spacing: float (4.0), space_after: float (8.0), bullet: String ("•")) void
    // Flows an arbitrarily nested bulleted or numbered list with per-level indentation and automatic page breaking.
    + fn nested_list(items: Array[ListItem], ordered: bool (false), style: TextStyle (TextStyle{}), indent: float (18.0), item_spacing: float (4.0), space_after: float (8.0)) void
    // Creates a new empty PDF document.
    + static fn new(options: DocumentOptions (DocumentOptions{})) Document
    // Moves flow output to the next column (or to column 0 of a new page if already on the last column).
    + fn next_column() Page
    // Forces a page break, appending a new page and resetting `cursor_y` to `content_top()`.
    + fn page_break() Page
    // Flows wrapped paragraph text across one or more pages, breaking cleanly between lines.
    + fn paragraph(text: String, style: TextStyle (TextStyle{}), space_after: float (8.0)) void
    // Flows mixed inline rich-text `spans` across one or more pages with automatic wrapping, mixed styling, baseline alignment, justification, and clickable links.
    + fn rich_paragraph(spans: Array[Span], align: TextAlign (TextAlign.left), line_height: float (1.35), space_after: float (8.0)) void
    // Advances the flow cursor downward by `pt` points.
    + fn spacer(pt: float) void
    // Renders a formatted table in the document flow with automatic cell wrapping, row striping, borders, per-cell overrides/colspan, oversized-row page splitting, and header repetition.
    + fn table(options: TableOptions) void
    // Convenience helper to render a `Table` builder directly without accessing `.options`.
    + fn table_builder(tbl: Table) void
    // Serializes the entire document into a PDF 1.4 byte string.
    + fn to_bytes() String
    // Streams the serialized PDF directly to `path` using a buffered file writer.
    + fn write_file(path: String) void !Error
    // Streams the serialized PDF directly into `writer` without buffering the whole PDF in memory.
    + fn write_into(writer: Writer) void !Error
    // Serializes the document directly into a caller-owned reusable `ByteBuffer`.
    + fn write_to_buffer(out: ByteBuffer) uint !Error
}
```

### Document

A PDF 1.4 document supporting both direct page drawing and flowing multi-page layout.

#### auto_bookmarks

When `true`, `Document.heading()` automatically registers outline bookmarks.

#### background

Optional custom background callback rendered behind every page `(page, page_num, total_pages)`.

#### compress

Controls FlateDecode (zlib) stream compression.

#### cursor_y

Current vertical flow cursor (top-down from the top of the current page).

#### footer

Optional custom footer callback `(page, page_num, total_pages)`.

#### footer_height

Reserved footer height in points.

#### footer_text

Optional simple footer text (supports `{page}` and `{pages}`).

#### header

Optional custom header callback `(page, page_num, total_pages)`.

#### header_footer_style

Style for `header_text` and `footer_text`.

#### header_height

Reserved header height in points.

#### header_text

Optional simple header text (supports `{page}` and `{pages}`).

#### margins

Page margins used by flow helpers.

#### metadata

PDF `/Info` metadata fields.

#### page_mode

Optional PDF viewer `/PageMode`.

#### page_size

Default page size for new pages.

#### pages

All pages currently in the document.

#### subset_fonts

Controls TrueType font subsetting when serializing embedded `.ttf` fonts.

#### watermark_options

Styling options for `watermark_text`.

#### watermark_text

Optional diagonal watermark text rendered behind every page.

#### add_destination

Registers a named destination (`/Names /Dests`) that `Page.dest_link` or `Span.dest_link`
can jump to from anywhere in the document (including forward references).

When `page_num` is `null`, targets the current page and `cursor_y`.

#### add_page

Appends a new page using `size` (or the document's default `page_size`) and optional
clockwise `rotation` (`0`, `90`, `180`, or `270`), resetting `cursor_y`.

#### attach_file

Embeds an arbitrary file attachment into the PDF (`/Names /EmbeddedFiles`).

#### attach_file_path

Reads a file from `path` and embeds it as a PDF attachment (`/Names /EmbeddedFiles`).

#### begin_columns

Starts a multi-column flow region with `count` equal-width columns separated by `gap` points.

Subsequent flow helpers (`heading`, `paragraph`, `rich_paragraph`, `list`, `image`, etc.)
automatically flow from column to column and wrap onto new pages. Finish with `end_columns()`.

#### bookmark

Adds an entry to the PDF document outline (`/Outlines` bookmarks tree).

`level` is 1-based (`1` = top-level chapter, `2` = section, `3` = subsection, ...).
When `page_num` is `null`, targets the current page and `cursor_y`.

#### callout

Renders a styled callout / notice box with an optional title, left accent bar, and wrapped body.

#### callout_rich

Renders a styled callout / notice box containing rich inline `spans`.

#### code_block

Renders a styled monospace code block with background, border, optional title header,
optional line numbers, preserved indentation, and automatic multi-page splitting.

#### content_bottom

Bottom y coordinate of the flow content area (above bottom margin and footer).

#### content_left

Left x coordinate of the active flow content area (or active column in multi-column mode).

#### content_top

Top y coordinate of the flow content area (below top margin and header).

#### content_width

Usable content width of the current page (or active column in multi-column mode).

#### current_page

Returns the active (last) page, creating the first page automatically if none exist yet.

#### embed_font

Embeds a TrueType (`.ttf`) font for full Unicode rendering (Type0 / CIDFontType2 / Identity-H)
with `/ToUnicode` CMap support for copy/paste and text search.

#### embed_font_file

Reads a TrueType (`.ttf`) font file from `path` and embeds it into the document.

#### embed_image

Auto-detects JPEG or PNG format from magic bytes and embeds the image.

#### embed_image_file

Reads a JPEG or PNG image from `path` (auto-detected) and embeds it into the document.

#### embed_jpeg

Embeds a JPEG image directly via `DCTDecode` without re-encoding (deduplicated automatically).

#### embed_jpeg_file

Reads a JPEG image from `path` and embeds it via `DCTDecode`.

#### embed_pixels

Embeds raw 8-bit pixel bytes (`channels` = `1` Grayscale, `3` RGB, or `4` RGBA with `/SMask`).

#### embed_png

Decodes and embeds a PNG image (Grayscale, RGB, RGBA, Grayscale+Alpha, Indexed Palette)
using FlateDecode with automatic `/SMask` transparency (deduplicated automatically).

#### embed_png_file

Reads a PNG image from `path` and embeds it into the document.

#### end_columns

Exits multi-column mode and advances `cursor_y` past the tallest column drawn.

#### ensure_space

Ensures at least `height` points remain in the current column/page, advancing if needed.

#### heading

Adds a heading at `level` (`1` = largest, `2`, `3`, `4`+) and advances the flow cursor.

Registers an outline bookmark when `bookmark` is `true`, or when `bookmark` is `null` and
`this.auto_bookmarks` is enabled.

#### hr

Draws a horizontal rule across the content width and advances the flow cursor.

#### image

Places an embedded image in the document flow with automatic page breaking and alignment.

#### image_cover

Places an embedded image scaled proportionally to cover `(width, height)` cleanly (cropped)
in the document flow with automatic page breaking and alignment.

#### image_fit

Places an embedded image scaled proportionally to fit within `(max_width, max_height)`
in the document flow with automatic page breaking and alignment.

#### keep_together

Executes `draw(doc)` as a keep-together block: if the block spills across a page or column
break and did not start at the top of the current column/page, rolls back and retries on
a fresh column/page so the block stays intact when it fits within one page.

#### list

Flows a bulleted (`ordered: false`) or numbered (`ordered: true`) list with hanging indent
and automatic page breaking.

#### nested_list

Flows an arbitrarily nested bulleted or numbered list with per-level indentation
and automatic page breaking.

#### new

Creates a new empty PDF document.

#### next_column

Moves flow output to the next column (or to column 0 of a new page if already on the last column).

#### page_break

Forces a page break, appending a new page and resetting `cursor_y` to `content_top()`.

#### paragraph

Flows wrapped paragraph text across one or more pages, breaking cleanly between lines.

Supports `TextAlign.justify`, `custom_font`, `opacity`, `underline`, `strikethrough`,
and `char_spacing`.

#### rich_paragraph

Flows mixed inline rich-text `spans` across one or more pages with automatic wrapping,
mixed styling, baseline alignment, justification, and clickable links.

#### spacer

Advances the flow cursor downward by `pt` points.

#### table

Renders a formatted table in the document flow with automatic cell wrapping, row striping,
borders, per-cell overrides/colspan, oversized-row page splitting, and header repetition.

#### table_builder

Convenience helper to render a `Table` builder directly without accessing `.options`.

#### to_bytes

Serializes the entire document into a PDF 1.4 byte string.

#### write_file

Streams the serialized PDF directly to `path` using a buffered file writer.

#### write_into

Streams the serialized PDF directly into `writer` without buffering the whole PDF in memory.

#### write_to_buffer

Serializes the document directly into a caller-owned reusable `ByteBuffer`.

Appends the complete PDF 1.4 byte stream to `out` and returns the number of bytes written.
Call `out.clear()` beforehand to reuse the buffer across multiple documents.

```js
// Configuration options for creating a `Document`.
+ struct DocumentOptions {
    // When `true`, `Document.heading()` automatically adds entries to the PDF `/Outlines` bookmark tree.
    + auto_bookmarks: bool
    // Custom background/underlay callback rendered *behind* page content: `(page, page_num, total_pages)`.
    + background: ?fn(Page, uint, uint)()
    // Enables FlateDecode (zlib) compression on content streams.
    + compress: bool
    // Custom footer render callback invoked per page during serialization: `(page, page_num, total_pages)`.
    + footer: ?fn(Page, uint, uint)()
    // Reserved vertical space in points at the bottom of the content area for page footers.
    + footer_height: float
    // Optional simple footer text rendered on every page (supports `{page}` and `{pages}`).
    + footer_text: String
    // Custom header render callback invoked per page during serialization: `(page, page_num, total_pages)`.
    + header: ?fn(Page, uint, uint)()
    // Style for `header_text` and `footer_text`.
    + header_footer_style: TextStyle
    // Reserved vertical space in points at the top of the content area for page headers.
    + header_height: float
    // Optional simple header text rendered on every page (supports `{page}` and `{pages}`).
    + header_text: String
    // Page margins used by flow layout helpers (`heading`, `paragraph`, `table`, etc.).
    + margins: Margins
    // Metadata written into the PDF `/Info` dictionary.
    + metadata: Metadata
    // Optional PDF viewer `/PageMode`.
    + page_mode: PageMode
    // Default page dimensions for pages added without an explicit size.
    + page_size: PageSize
    // Enables TrueType (`.ttf`) font subsetting to embed only used glyphs.
    + subset_fonts: bool
    // Styling options for `watermark_text`.
    + watermark_options: WatermarkOptions
    // Optional diagonal watermark text rendered behind every page.
    + watermark_text: String
}
```

### DocumentOptions

Configuration options for creating a `Document`.

#### auto_bookmarks

When `true`, `Document.heading()` automatically adds entries to the PDF `/Outlines` bookmark tree.

#### background

Custom background/underlay callback rendered *behind* page content: `(page, page_num, total_pages)`.

#### compress

Enables FlateDecode (zlib) compression on content streams.

#### footer

Custom footer render callback invoked per page during serialization: `(page, page_num, total_pages)`.

#### footer_height

Reserved vertical space in points at the bottom of the content area for page footers.

#### footer_text

Optional simple footer text rendered on every page (supports `{page}` and `{pages}`).

#### header

Custom header render callback invoked per page during serialization: `(page, page_num, total_pages)`.

#### header_footer_style

Style for `header_text` and `footer_text`.

#### header_height

Reserved vertical space in points at the top of the content area for page headers.

#### header_text

Optional simple header text rendered on every page (supports `{page}` and `{pages}`).

#### margins

Page margins used by flow layout helpers (`heading`, `paragraph`, `table`, etc.).

#### metadata

Metadata written into the PDF `/Info` dictionary.

#### page_mode

Optional PDF viewer `/PageMode`.

#### page_size

Default page dimensions for pages added without an explicit size.

#### subset_fonts

Enables TrueType (`.ttf`) font subsetting to embed only used glyphs.

#### watermark_options

Styling options for `watermark_text`.

#### watermark_text

Optional diagonal watermark text rendered behind every page.

```js
// Stroke, fill, dash, and opacity settings for vector drawing primitives.
+ struct DrawStyle {
    // Dash pattern lengths in points (empty for a solid stroke).
    + dash: Array[float]
    // Starting offset into the dash pattern in points.
    + dash_phase: float
    // When `true`, uses the even-odd fill rule (`f*` / `B*`) instead of nonzero winding (`f` / `B`).
    + even_odd: bool
    // Fill color; `null` disables filling.
    + fill_color: ?Color
    // Fill opacity (`0.0..1.0`).
    + fill_opacity: float
    // Line cap style: `0` = butt, `1` = round, `2` = projecting square.
    + line_cap: u8
    // Line join style: `0` = miter, `1` = round, `2` = bevel.
    + line_join: u8
    // Stroke width in points.
    + line_width: float
    // Miter limit ratio (`M` operator); `0.0` uses the PDF default (`10.0`).
    + miter_limit: float
    // Stroke color; `null` disables stroking.
    + stroke_color: ?Color
    // Stroke opacity (`0.0..1.0`).
    + stroke_opacity: float
}
```

### DrawStyle

Stroke, fill, dash, and opacity settings for vector drawing primitives.

#### dash

Dash pattern lengths in points (empty for a solid stroke).

#### dash_phase

Starting offset into the dash pattern in points.

#### even_odd

When `true`, uses the even-odd fill rule (`f*` / `B*`) instead of nonzero winding (`f` / `B`).

#### fill_color

Fill color; `null` disables filling.

#### fill_opacity

Fill opacity (`0.0..1.0`).

#### line_cap

Line cap style: `0` = butt, `1` = round, `2` = projecting square.

#### line_join

Line join style: `0` = miter, `1` = round, `2` = bevel.

#### line_width

Stroke width in points.

#### miter_limit

Miter limit ratio (`M` operator); `0.0` uses the PDF default (`10.0`).

#### stroke_color

Stroke color; `null` disables stroking.

#### stroke_opacity

Stroke opacity (`0.0..1.0`).

```js
// Thrown when building or writing a PDF fails.
+ union Error {
    invalid_image(String)
    invalid_argument(String)
    io(String)

    + get message: String
    + fn to_string() String
}
```

### Error

Thrown when building or writing a PDF fails.

- `invalid_image(message)`: the supplied image bytes or dimensions are invalid or unsupported.
- `invalid_argument(message)`: a caller passed an invalid font, hex color, option, or exceeded PDF limits.
- `io(message)`: reading a resource file or writing the PDF to a file or `io.Writer` failed.

```js
// Groups regular, bold, italic, and bold-italic fonts into a reusable typographic family.
+ struct FontFamily {
    + bold: Font
    + bold_italic: Font
    + custom_bold: ?FontRef
    + custom_bold_italic: ?FontRef
    + custom_italic: ?FontRef
    + custom_regular: ?FontRef
    + italic: Font
    + regular: Font

    // Returns a bold-italic `TextStyle` from this family.
    + fn bold_italic_style(size: float (11.0), color: Color (Color.black())) TextStyle
    // Returns a bold `TextStyle` from this family.
    + fn bold_style(size: float (11.0), color: Color (Color.black())) TextStyle
    // Standard Courier monospace family.
    + static fn courier() FontFamily
    // Creates a family backed by embedded TrueType (`FontRef`) variants.
    + static fn custom(regular: FontRef, bold: ?FontRef (null), italic: ?FontRef (null), bold_italic: ?FontRef (null)) FontFamily
    // Standard Helvetica family.
    + static fn helvetica() FontFamily
    // Returns an italic `TextStyle` from this family.
    + fn italic_style(size: float (11.0), color: Color (Color.black())) TextStyle
    // Returns a regular `TextStyle` from this family.
    + fn regular_style(size: float (11.0), color: Color (Color.black())) TextStyle
    // Standard Times family.
    + static fn times() FontFamily
}
```

### FontFamily

Groups regular, bold, italic, and bold-italic fonts into a reusable typographic family.

Works with both standard PDF Type1 fonts and embedded TrueType (`FontRef`) font families.

#### bold_italic_style

Returns a bold-italic `TextStyle` from this family.

#### bold_style

Returns a bold `TextStyle` from this family.

#### courier

Standard Courier monospace family.

#### custom

Creates a family backed by embedded TrueType (`FontRef`) variants.

Missing variants fall back to `regular` (or `bold` for `bold_italic`).

#### helvetica

Standard Helvetica family.

#### italic_style

Returns an italic `TextStyle` from this family.

#### regular_style

Returns a regular `TextStyle` from this family.

#### times

Standard Times family.

```js
// A handle to a TrueType (`.ttf`) Unicode font embedded in a `Document`.
+ class FontRef {
    // Normalized typographic ascent (`ascender / units_per_em`, positive).
    ~ ascent: float
    // Normalized cap height (`cap_height / units_per_em`, positive).
    ~ cap_height: float
    // Normalized typographic descent (`descender / units_per_em`, typically negative).
    ~ descent: float
    // 1-based custom font resource identifier (`CF1`, `CF2`, ...).
    ~ id: uint
    // Sanitized PostScript font name used in PDF `/BaseFont`.
    ~ name: String
    // Total number of glyphs in the font (`maxp.numGlyphs`).
    ~ num_glyphs: u16
    // Font design units per em (`head.unitsPerEm`).
    ~ units_per_em: u16

    // Returns the typographic ascent in points at `size`.
    + fn ascent_at(size: float) float
    // Returns the cap height in points at `size`.
    + fn cap_height_at(size: float) float
    // Returns the typographic descent in points at `size` (typically negative).
    + fn descent_at(size: float) float
    // Looks up the glyph ID (GID) for a Unicode scalar value `codepoint`.
    + fn glyph_id(codepoint: u32) u16
    // Returns the advance width of `gid` in 1/1000 em units.
    + fn glyph_width(gid: u16) u16
    // Returns `true` if the font contains TrueType `kern` pairs.
    + fn has_kerning() bool
    // Returns the horizontal kerning adjustment between `left_gid` and `right_gid` in 1/1000 em units.
    + fn kerning(left_gid: u16, right_gid: u16) i16
    // Measures the rendered width of `text` in points at `size`.
    + fn measure_text(text: String, size: float) float
    // Measures the rendered width of UTF-8 `text` bytes in points at `size` with zero allocations.
    + fn measure_text_bytes(text: local &[u8], size: float) float
    // Returns the PDF font resource name (e.g. `"CF1"`).
    + fn resource_name() String
}
```

### FontRef

A handle to a TrueType (`.ttf`) Unicode font embedded in a `Document`.

Assign this to `TextStyle.custom_font` to render full Unicode text (Latin Extended,
Cyrillic, Greek, CJK, symbols, etc.) with accurate glyph metrics and searchable/copyable
`/ToUnicode` text extraction.

#### ascent

Normalized typographic ascent (`ascender / units_per_em`, positive).

#### cap_height

Normalized cap height (`cap_height / units_per_em`, positive).

#### descent

Normalized typographic descent (`descender / units_per_em`, typically negative).

#### id

1-based custom font resource identifier (`CF1`, `CF2`, ...).

#### name

Sanitized PostScript font name used in PDF `/BaseFont`.

#### num_glyphs

Total number of glyphs in the font (`maxp.numGlyphs`).

#### units_per_em

Font design units per em (`head.unitsPerEm`).

#### ascent_at

Returns the typographic ascent in points at `size`.

#### cap_height_at

Returns the cap height in points at `size`.

#### descent_at

Returns the typographic descent in points at `size` (typically negative).

#### glyph_id

Looks up the glyph ID (GID) for a Unicode scalar value `codepoint`.

Returns `0` (`.notdef`) if the font does not contain a glyph for `codepoint`.

#### glyph_width

Returns the advance width of `gid` in 1/1000 em units.

#### has_kerning

Returns `true` if the font contains TrueType `kern` pairs.

#### kerning

Returns the horizontal kerning adjustment between `left_gid` and `right_gid` in 1/1000 em units.

#### measure_text

Measures the rendered width of `text` in points at `size`.

#### measure_text_bytes

Measures the rendered width of UTF-8 `text` bytes in points at `size` with zero allocations.

#### resource_name

Returns the PDF font resource name (e.g. `"CF1"`).

```js
// A handle to an image embedded in a `Document`, ready to draw on any page.
+ class ImageRef {
    // Number of color channels (`1` = grayscale, `2` = grayscale+alpha, `3` = RGB, `4` = RGBA/CMYK).
    ~ channels: u8
    // Pixel height of the embedded image.
    ~ height: uint
    // 1-based image resource identifier (`Im1`, `Im2`, ...).
    ~ id: uint
    // Pixel width of the embedded image.
    ~ width: uint

    // Returns the PDF XObject resource name (e.g. `"Im1"`).
    + fn resource_name() String
}
```

### ImageRef

A handle to an image embedded in a `Document`, ready to draw on any page.

#### channels

Number of color channels (`1` = grayscale, `2` = grayscale+alpha, `3` = RGB, `4` = RGBA/CMYK).

#### height

Pixel height of the embedded image.

#### id

1-based image resource identifier (`Im1`, `Im2`, ...).

#### width

Pixel width of the embedded image.

#### resource_name

Returns the PDF XObject resource name (e.g. `"Im1"`).

```js
// Reusable, zero-allocation O(n) streaming line wrapper over UTF-8 byte slices.
+ class LineWrapper {
    // Creates a `LineWrapper` configured from a `TextStyle` (including `custom_font` and `char_spacing`).
    + static fn from_style(max_width: float, style: TextStyle) LineWrapper
    // Creates a `LineWrapper` for a standard Type1 `font` at `size` points.
    + static fn new(max_width: float, font: Font, size: float, char_spacing: float (0.0)) LineWrapper
    // Returns the next wrapped line as a `TextRange` into `text`, or `null` when complete.
    + fn next(text: local &[u8]) ?TextRange
    // Resets the cursor so this wrapper can be reused on a new input slice.
    + fn reset(max_width: ?float (null)) void
}
```

### LineWrapper

Reusable, zero-allocation O(n) streaming line wrapper over UTF-8 byte slices.

Call `next(text)` repeatedly with the same `text` slice to obtain each wrapped `TextRange`,
then call `reset()` to reuse the wrapper for another input without allocating.

#### from_style

Creates a `LineWrapper` configured from a `TextStyle` (including `custom_font` and `char_spacing`).

#### new

Creates a `LineWrapper` for a standard Type1 `font` at `size` points.

#### next

Returns the next wrapped line as a `TextRange` into `text`, or `null` when complete.

#### reset

Resets the cursor so this wrapper can be reused on a new input slice.

```js
// Axial (linear) gradient specification in top-left page coordinates.
+ struct LinearGradient {
    // Extend end color beyond `(x2, y2)`.
    + extend_end: bool
    // Extend start color beyond `(x1, y1)`.
    + extend_start: bool
    // Ordered color stops from `0.0` to `1.0` (at least 2 stops).
    + stops: Array[ColorStop]
    + x1: float
    + x2: float
    + y1: float
    + y2: float

    // Creates a two-stop linear gradient from `(x1, y1)` to `(x2, y2)`.
    + static fn new(x1: float, y1: float, x2: float, y2: float, from: Color, to: Color) LinearGradient
}
```

### LinearGradient

Axial (linear) gradient specification in top-left page coordinates.

#### extend_end

Extend end color beyond `(x2, y2)`.

#### extend_start

Extend start color beyond `(x1, y1)`.

#### stops

Ordered color stops from `0.0` to `1.0` (at least 2 stops).

#### new

Creates a two-stop linear gradient from `(x1, y1)` to `(x2, y2)`.

```js
// An item in a nested bulleted or numbered list (`Document.nested_list`).
+ struct ListItem {
    // Optional nested child items rendered with additional indentation.
    + children: Array[ListItem]
    // Optional ordering override for `children` (`null` inherits parent list ordering).
    + children_ordered: ?bool
    // Item text content.
    + text: String

    // Creates a `ListItem` with optional nested `children`.
    + static fn new(text: String, children: Array[ListItem] (.{}), children_ordered: ?bool (null)) ListItem
}
```

### ListItem

An item in a nested bulleted or numbered list (`Document.nested_list`).

#### children

Optional nested child items rendered with additional indentation.

#### children_ordered

Optional ordering override for `children` (`null` inherits parent list ordering).

#### text

Item text content.

#### new

Creates a `ListItem` with optional nested `children`.

```js
// Page margins in points (`1 pt = 1/72 inch`).
+ struct Margins {
    + bottom: float
    + left: float
    + right: float
    + top: float

    // Separate vertical (`top`/`bottom`) and horizontal (`left`/`right`) margins.
    + static fn symmetric(vertical: float, horizontal: float) Margins
    // Equal margin on all four sides.
    + static fn uniform(v: float) Margins
}
```

### Margins

Page margins in points (`1 pt = 1/72 inch`).

#### symmetric

Separate vertical (`top`/`bottom`) and horizontal (`left`/`right`) margins.

#### uniform

Equal margin on all four sides.

```js
// Document information metadata written into the PDF `/Info` dictionary.
+ struct Metadata {
    + author: String
    // Optional PDF `/CreationDate` string (e.g. `"D:20261120120000Z"`).
    + creation_date: String
    + creator: String
    + keywords: String
    // Optional PDF `/ModDate` string (e.g. `"D:20261120120000Z"`).
    + mod_date: String
    // Optional PDF `/Producer` string.
    + producer: String
    + subject: String
    + title: String
}
```

### Metadata

Document information metadata written into the PDF `/Info` dictionary.

#### creation_date

Optional PDF `/CreationDate` string (e.g. `"D:20261120120000Z"`).

#### mod_date

Optional PDF `/ModDate` string (e.g. `"D:20261120120000Z"`).

#### producer

Optional PDF `/Producer` string.

```js
// A single page in a PDF document.
+ class Page {
    // Page height in points.
    ~ height: float
    // 1-based page number within the document.
    ~ number: uint
    // Page display rotation in clockwise degrees (`0`, `90`, `180`, or `270`).
    ~ rotation: uint
    // Page width in points.
    ~ width: float

    // Draws a circle centered at `(cx, cy)` with `radius` points (zero-allocation direct emission).
    + fn circle(cx: float, cy: float, radius: float, style: DrawStyle) void
    // Intersects the current clipping region with a custom vector `Path`.
    + fn clip_path(p: Path, even_odd: bool (false)) void
    // Intersects the current clipping region with the rectangle `(x, y, w, h)`.
    + fn clip_rect(x: float, y: float, w: float, h: float) void
    // Adds an internal clickable link over `(x, y, w, h)` jumping to a named destination registered via `Document.add_destination(name, ...)`.
    + fn dest_link(x: float, y: float, w: float, h: float, dest_name: String) void
    // Draws an ellipse centered at `(cx, cy)` with radii `(rx, ry)` (zero-allocation direct emission).
    + fn ellipse(cx: float, cy: float, rx: float, ry: float, style: DrawStyle) void
    // Fills rectangle `(x, y, w, h)` with a linear gradient.
    + fn fill_linear_gradient(x: float, y: float, w: float, h: float, gradient: LinearGradient, opacity: float (1.0)) void
    // Fills custom vector `Path` with a linear gradient.
    + fn fill_path_linear_gradient(p: Path, gradient: LinearGradient, even_odd: bool (false), opacity: float (1.0)) void
    // Fills custom vector `Path` with a radial gradient.
    + fn fill_path_radial_gradient(p: Path, gradient: RadialGradient, even_odd: bool (false), opacity: float (1.0)) void
    // Fills rectangle `(x, y, w, h)` with a radial gradient.
    + fn fill_radial_gradient(x: float, y: float, w: float, h: float, gradient: RadialGradient, opacity: float (1.0)) void
    // Convenience helper for drawing a solid filled rectangle.
    + fn filled_rect(x: float, y: float, w: float, h: float, color: Color, opacity: float (1.0)) void
    // Adds a PDF highlight markup annotation (`/Subtype /Highlight`) over `(x, y, w, h)`.
    + fn highlight(x: float, y: float, w: float, h: float, color: Color (Color.hex(0xFEF08A)), contents: String ("")) void
    // Draws an embedded image at top-left `(x, y)` scaled to `width` by `height` points.
    + fn image(img: ImageRef, x: float, y: float, width: float, height: float, opacity: float (1.0)) void
    // Draws an embedded image scaled proportionally to cover `(x, y, width, height)` completely, cropping overflow cleanly with a clipping rectangle.
    + fn image_cover(img: ImageRef, x: float, y: float, width: float, height: float, opacity: float (1.0)) void
    // Draws an embedded image scaled proportionally to fit inside `(max_width, max_height)` at `(x, y)`.
    + fn image_fit(img: ImageRef, x: float, y: float, max_width: float, max_height: float, align: TextAlign (TextAlign.left), opacity: float (1.0)) (float, float)
    // Draws a straight line from `(x1, y1)` to `(x2, y2)`.
    + fn line(x1: float, y1: float, x2: float, y2: float, color: Color (Color.black()), line_width: float (1.0), dash: Array[float] (.{}), opacity: float (1.0)) void
    // Adds a clickable URI hyperlink annotation over rectangle `(x, y, w, h)`.
    + fn link(x: float, y: float, w: float, h: float, url: String) void
    // Adds a PDF sticky-note text annotation (`/Subtype /Text`) at `(x, y)`.
    + fn note(x: float, y: float, contents: String, title: String (""), color: Color (Color.hex(0xFACC15)), open: bool (false)) void
    // Adds an internal clickable link over `(x, y, w, h)` jumping to 1-based `target_page` at `target_y`.
    + fn page_link(x: float, y: float, w: float, h: float, target_page: uint, target_y: float (0.0)) void
    // Draws a custom vector `Path` using `style`.
    + fn path(p: Path, style: DrawStyle) void
    // Draws a closed polygon connecting `points` in order.
    + fn polygon(points: Array[Point], style: DrawStyle) void
    // Draws an open polyline connecting `points` in order.
    + fn polyline(points: Array[Point], style: DrawStyle) void
    // Draws a rectangle with top-left corner `(x, y)`, width `w`, and height `h`.
    + fn rect(x: float, y: float, w: float, h: float, style: DrawStyle) void
    // Restores the most recently saved PDF graphics state (`Q`).
    + fn restore() void
    // Wraps and draws mixed inline rich-text `spans` inside a box of `width` points at `(x, y)`.
    + fn rich_text(x: float, y: float, width: float, spans: Array[Span], align: TextAlign (TextAlign.left), line_height: float (1.35)) float
    // Rotates the coordinate system clockwise by `degrees` around `(cx, cy)` in top-left points.
    + fn rotate(degrees: float, cx: float (0.0), cy: float (0.0)) void
    // Draws a rectangle with rounded corners of `radius` points (zero-allocation direct emission).
    + fn rounded_rect(x: float, y: float, w: float, h: float, radius: float, style: DrawStyle) void
    // Saves the current PDF graphics state onto the stack (`q`). Pair with `restore()`.
    + fn save() void
    // Scales the coordinate system by `(sx, sy)` around optional origin `(ox, oy)` in top-left points.
    + fn scale(sx: float, sy: float, ox: float (0.0), oy: float (0.0)) void
    // Sets the PDF `/Rotate` display angle in clockwise degrees (`0`, `90`, `180`, or `270`).
    + fn set_rotation(degrees: uint) void
    // Convenience helper for drawing a stroked rectangle outline.
    + fn stroked_rect(x: float, y: float, w: float, h: float, color: Color, line_width: float (1.0)) void
    // Draws a single line of `text` with its top-left corner at `(x, y)`.
    + fn text(x: float, y: float, text: String, style: TextStyle (TextStyle{})) void
    // Draws a single line of `text` aligned horizontally within `[x, x + width]`.
    + fn text_aligned(x: float, y: float, width: float, text: String, style: TextStyle (TextStyle{})) void
    // Draws a single line of UTF-8 `text` bytes aligned horizontally within `[x, x + width]`.
    + fn text_aligned_bytes(x: float, y: float, width: float, text: local &[u8], style: TextStyle (TextStyle{})) void
    // Draws a single line of UTF-8 `text` bytes at `(x, y)` with zero intermediate string allocations.
    + fn text_bytes(x: float, y: float, text: local &[u8], style: TextStyle (TextStyle{})) void
    // Draws a single line of `text` justified across `width` points.
    + fn text_justified(x: float, y: float, width: float, text: String, style: TextStyle (TextStyle{})) void
    // Draws a single line of UTF-8 `text` bytes justified across `width` points.
    + fn text_justified_bytes(x: float, y: float, width: float, text: local &[u8], style: TextStyle (TextStyle{})) void
    // Wraps and draws `text` inside a box of `width` points starting at `(x, y)`.
    + fn text_wrapped(x: float, y: float, width: float, text: String, style: TextStyle (TextStyle{})) float
    // Concatenates a raw PDF affine transformation matrix `[a b c d e f] cm`.
    + fn transform(a: float, b: float, c: float, d: float, e: float, f: float) void
    // Translates the coordinate system by `(tx, ty)` in top-left page points.
    + fn translate(tx: float, ty: float) void
    // Renders a centered, rotated semi-transparent watermark across this page.
    + fn watermark(text: String, options: WatermarkOptions (WatermarkOptions{})) void
}
```

### Page

A single page in a PDF document.

All coordinates use a **top-left origin**: `(0, 0)` is the top-left corner of the page,
`x` increases to the right, and `y` increases downward, measured in points (`1 pt = 1/72 inch`).

#### height

Page height in points.

#### number

1-based page number within the document.

#### rotation

Page display rotation in clockwise degrees (`0`, `90`, `180`, or `270`).

#### width

Page width in points.

#### circle

Draws a circle centered at `(cx, cy)` with `radius` points (zero-allocation direct emission).

#### clip_path

Intersects the current clipping region with a custom vector `Path`.

Set `even_odd: true` to use the even-odd clipping rule (`W*`). Wrap with `save()`/`restore()`.

#### clip_rect

Intersects the current clipping region with the rectangle `(x, y, w, h)`.

Wrap with `save()` and `restore()` to limit the clip to subsequent drawing calls.

#### dest_link

Adds an internal clickable link over `(x, y, w, h)` jumping to a named destination
registered via `Document.add_destination(name, ...)`.

#### ellipse

Draws an ellipse centered at `(cx, cy)` with radii `(rx, ry)` (zero-allocation direct emission).

#### fill_linear_gradient

Fills rectangle `(x, y, w, h)` with a linear gradient.

#### fill_path_linear_gradient

Fills custom vector `Path` with a linear gradient.

#### fill_path_radial_gradient

Fills custom vector `Path` with a radial gradient.

#### fill_radial_gradient

Fills rectangle `(x, y, w, h)` with a radial gradient.

#### filled_rect

Convenience helper for drawing a solid filled rectangle.

#### highlight

Adds a PDF highlight markup annotation (`/Subtype /Highlight`) over `(x, y, w, h)`.

#### image

Draws an embedded image at top-left `(x, y)` scaled to `width` by `height` points.

#### image_cover

Draws an embedded image scaled proportionally to cover `(x, y, width, height)` completely,
cropping overflow cleanly with a clipping rectangle.

#### image_fit

Draws an embedded image scaled proportionally to fit inside `(max_width, max_height)` at `(x, y)`.

Returns the rendered `(width, height)` in points.

#### line

Draws a straight line from `(x1, y1)` to `(x2, y2)`.

#### link

Adds a clickable URI hyperlink annotation over rectangle `(x, y, w, h)`.

#### note

Adds a PDF sticky-note text annotation (`/Subtype /Text`) at `(x, y)`.

#### page_link

Adds an internal clickable link over `(x, y, w, h)` jumping to 1-based `target_page` at `target_y`.

#### path

Draws a custom vector `Path` using `style`.

#### polygon

Draws a closed polygon connecting `points` in order.

#### polyline

Draws an open polyline connecting `points` in order.

#### rect

Draws a rectangle with top-left corner `(x, y)`, width `w`, and height `h`.

#### restore

Restores the most recently saved PDF graphics state (`Q`).

#### rich_text

Wraps and draws mixed inline rich-text `spans` inside a box of `width` points at `(x, y)`.

Supports mixed fonts (Type1 and TrueType), sizes, colors, opacity, underline/strikethrough,
alignment (including `justify`), and clickable URI/page link annotations.
Returns the total vertical height consumed in points.

#### rotate

Rotates the coordinate system clockwise by `degrees` around `(cx, cy)` in top-left points.

#### rounded_rect

Draws a rectangle with rounded corners of `radius` points (zero-allocation direct emission).

#### save

Saves the current PDF graphics state onto the stack (`q`). Pair with `restore()`.

#### scale

Scales the coordinate system by `(sx, sy)` around optional origin `(ox, oy)` in top-left points.

#### set_rotation

Sets the PDF `/Rotate` display angle in clockwise degrees (`0`, `90`, `180`, or `270`).

Invalid values are normalized to `0`.

#### stroked_rect

Convenience helper for drawing a stroked rectangle outline.

#### text

Draws a single line of `text` with its top-left corner at `(x, y)`.

#### text_aligned

Draws a single line of `text` aligned horizontally within `[x, x + width]`.

#### text_aligned_bytes

Draws a single line of UTF-8 `text` bytes aligned horizontally within `[x, x + width]`.

#### text_bytes

Draws a single line of UTF-8 `text` bytes at `(x, y)` with zero intermediate string allocations.

#### text_justified

Draws a single line of `text` justified across `width` points.

#### text_justified_bytes

Draws a single line of UTF-8 `text` bytes justified across `width` points.

Uses PDF `Tw` word spacing for Type1 fonts and `TJ` glyph adjustments for TrueType fonts.

#### text_wrapped

Wraps and draws `text` inside a box of `width` points starting at `(x, y)`.

When `style.align == TextAlign.justify`, all wrapped non-final lines of each paragraph are
justified while the final line of each paragraph stays left-aligned.
Returns the total vertical height consumed in points.

#### transform

Concatenates a raw PDF affine transformation matrix `[a b c d e f] cm`.

#### translate

Translates the coordinate system by `(tx, ty)` in top-left page points.

#### watermark

Renders a centered, rotated semi-transparent watermark across this page.

```js
// Dimensions of a PDF page in points (`1 pt = 1/72 inch`).
+ struct PageSize {
    // Page height in points.
    + height: float
    // Page width in points.
    + width: float

    // ISO A3 (`841.89 x 1190.55 pt`, `297 x 420 mm`).
    + static fn a3() PageSize
    // ISO A4 (`595.28 x 841.89 pt`, `210 x 297 mm`).
    + static fn a4() PageSize
    // ISO A5 (`419.53 x 595.28 pt`, `148 x 210 mm`).
    + static fn a5() PageSize
    // ISO A6 (`297.64 x 419.53 pt`, `105 x 148 mm`).
    + static fn a6() PageSize
    // ISO B4 (`708.66 x 1000.63 pt`, `250 x 353 mm`).
    + static fn b4() PageSize
    // ISO B5 (`498.90 x 708.66 pt`, `176 x 250 mm`).
    + static fn b5() PageSize
    // Custom page dimensions in points.
    + static fn custom(width: float, height: float) PageSize
    // US Executive (`522 x 756 pt`, `7.25 x 10.5 in`).
    + static fn executive() PageSize
    // Returns a landscape orientation of this size (`width >= height`).
    + fn landscape() PageSize
    // US Legal (`612 x 1008 pt`, `8.5 x 14 in`).
    + static fn legal() PageSize
    // US Letter (`612 x 792 pt`, `8.5 x 11 in`).
    + static fn letter() PageSize
    // Returns a portrait orientation of this size (`height >= width`).
    + fn portrait() PageSize
    // US Tabloid (`792 x 1224 pt`, `11 x 17 in`).
    + static fn tabloid() PageSize
}
```

### PageSize

Dimensions of a PDF page in points (`1 pt = 1/72 inch`).

#### height

Page height in points.

#### width

Page width in points.

#### a3

ISO A3 (`841.89 x 1190.55 pt`, `297 x 420 mm`).

#### a4

ISO A4 (`595.28 x 841.89 pt`, `210 x 297 mm`).

#### a5

ISO A5 (`419.53 x 595.28 pt`, `148 x 210 mm`).

#### a6

ISO A6 (`297.64 x 419.53 pt`, `105 x 148 mm`).

#### b4

ISO B4 (`708.66 x 1000.63 pt`, `250 x 353 mm`).

#### b5

ISO B5 (`498.90 x 708.66 pt`, `176 x 250 mm`).

#### custom

Custom page dimensions in points.

#### executive

US Executive (`522 x 756 pt`, `7.25 x 10.5 in`).

#### landscape

Returns a landscape orientation of this size (`width >= height`).

#### legal

US Legal (`612 x 1008 pt`, `8.5 x 14 in`).

#### letter

US Letter (`612 x 792 pt`, `8.5 x 11 in`).

#### portrait

Returns a portrait orientation of this size (`height >= width`).

#### tabloid

US Tabloid (`792 x 1224 pt`, `11 x 17 in`).

```js
// A reusable sequence of vector path commands in top-left page coordinates.
+ class Path {
    // Appends an elliptical arc centered at `(cx, cy)` with radii `(rx, ry)` from `start_deg` to `end_deg`.
    + fn arc(cx: float, cy: float, rx: float, ry: float, start_deg: float, end_deg: float) Path
    // Appends a closed circle subpath centered at `(cx, cy)` with `radius`.
    + fn circle(cx: float, cy: float, radius: float) Path
    // Clears all path segments so this `Path` can be reused without re-allocating.
    + fn clear() Path
    // Closes the current subpath back to its starting point.
    + fn close() Path
    // Appends a cubic Bezier curve with control points `(cx1, cy1)` and `(cx2, cy2)` to `(x, y)`.
    + fn curve_to(cx1: float, cy1: float, cx2: float, cy2: float, x: float, y: float) Path
    // Appends a closed ellipse subpath centered at `(cx, cy)` with radii `(rx, ry)`.
    + fn ellipse(cx: float, cy: float, rx: float, ry: float) Path
    // Appends a straight line segment to `(x, y)`.
    + fn line_to(x: float, y: float) Path
    // Starts a new subpath at `(x, y)`.
    + fn move_to(x: float, y: float) Path
    // Creates an empty vector path.
    + static fn new() Path
    // Appends a quadratic Bezier curve with control point `(cx, cy)` to `(x, y)`.
    + fn quad_to(cx: float, cy: float, x: float, y: float) Path
    // Appends a closed rectangle subpath at `(x, y)` with width `w` and height `h`.
    + fn rect(x: float, y: float, w: float, h: float) Path
    // Appends a closed rounded rectangle subpath at `(x, y)` with corner radius `radius`.
    + fn rounded_rect(x: float, y: float, w: float, h: float, radius: float) Path
}
```

### Path

A reusable sequence of vector path commands in top-left page coordinates.

#### arc

Appends an elliptical arc centered at `(cx, cy)` with radii `(rx, ry)` from `start_deg` to `end_deg`.

Angles are measured in degrees clockwise from the positive x-axis (top-left coordinate system).
If the path has no current point, moves to the arc start; otherwise connects with `line_to`.

#### circle

Appends a closed circle subpath centered at `(cx, cy)` with `radius`.

#### clear

Clears all path segments so this `Path` can be reused without re-allocating.

#### close

Closes the current subpath back to its starting point.

#### curve_to

Appends a cubic Bezier curve with control points `(cx1, cy1)` and `(cx2, cy2)` to `(x, y)`.

#### ellipse

Appends a closed ellipse subpath centered at `(cx, cy)` with radii `(rx, ry)`.

#### line_to

Appends a straight line segment to `(x, y)`.

#### move_to

Starts a new subpath at `(x, y)`.

#### new

Creates an empty vector path.

#### quad_to

Appends a quadratic Bezier curve with control point `(cx, cy)` to `(x, y)`.

Automatically elevates the quadratic curve to an exact cubic Bezier curve.

#### rect

Appends a closed rectangle subpath at `(x, y)` with width `w` and height `h`.

#### rounded_rect

Appends a closed rounded rectangle subpath at `(x, y)` with corner radius `radius`.

```js
// A 2D point in top-left page coordinates (points).
+ struct Point {
    + x: float
    + y: float

    // Creates a `Point` at `(x, y)`.
    + static fn new(x: float, y: float) Point
}
```

### Point

A 2D point in top-left page coordinates (points).

#### new

Creates a `Point` at `(x, y)`.

```js
// Radial gradient specification in top-left page coordinates between two circles.
+ struct RadialGradient {
    // Extend end color beyond the end circle.
    + extend_end: bool
    // Extend start color beyond the start circle.
    + extend_start: bool
    + r1: float
    + r2: float
    // Ordered color stops from `0.0` to `1.0` (at least 2 stops).
    + stops: Array[ColorStop]
    + x1: float
    + x2: float
    + y1: float
    + y2: float

    // Creates a two-stop radial gradient between `(x1, y1, r1)` and `(x2, y2, r2)`.
    + static fn new(x1: float, y1: float, r1: float, x2: float, y2: float, r2: float, from: Color, to: Color) RadialGradient
}
```

### RadialGradient

Radial gradient specification in top-left page coordinates between two circles.

#### extend_end

Extend end color beyond the end circle.

#### extend_start

Extend start color beyond the start circle.

#### stops

Ordered color stops from `0.0` to `1.0` (at least 2 stops).

#### new

Creates a two-stop radial gradient between `(x1, y1, r1)` and `(x2, y2, r2)`.

```js
// An inline rich-text run with independent styling and optional link target.
+ struct Span {
    // Optional inline background highlight color (e.g. for inline code or badges).
    + bg_color: ?Color
    // Optional named destination target registered via `Document.add_destination`.
    + link_dest: String
    // Optional 1-based internal target page number (`0` disables page link).
    + link_page: uint
    // Optional clickable URI link attached to this span.
    + link_url: String
    // Optional top-down `y` destination on `link_page` in points.
    + link_y: float
    // Typography style applied to this span.
    + style: TextStyle
    // UTF-8 text content of this span.
    + text: String

    // Creates a bold Helvetica span.
    + static fn bold(text: String, size: float (11.0), color: Color (Color.black())) Span
    // Creates a monospace inline code span with an optional background highlight.
    + static fn code(text: String, size: float (10.0), color: Color (Color.hex(0x0F172A)), bg_color: ?Color (Color.hex(0xF1F5F9))) Span
    // Creates a clickable named-destination link span.
    + static fn dest_link(text: String, dest_name: String, style: ?TextStyle (null)) Span
    // Creates an italic/oblique Helvetica span.
    + static fn italic(text: String, size: float (11.0), color: Color (Color.black())) Span
    // Creates a clickable underlined hyperlink span.
    + static fn link(text: String, url: String, style: ?TextStyle (null)) Span
    // Creates a styled rich-text span.
    + static fn new(text: String, style: TextStyle (TextStyle{})) Span
    // Creates a clickable internal page-jump link span.
    + static fn page_link(text: String, target_page: uint, target_y: float (0.0), style: ?TextStyle (null)) Span
    // Creates a plain Helvetica span.
    + static fn plain(text: String, size: float (11.0), color: Color (Color.black())) Span
}
```

### Span

An inline rich-text run with independent styling and optional link target.

#### bg_color

Optional inline background highlight color (e.g. for inline code or badges).

#### link_dest

Optional named destination target registered via `Document.add_destination`.

#### link_page

Optional 1-based internal target page number (`0` disables page link).

#### link_url

Optional clickable URI link attached to this span.

#### link_y

Optional top-down `y` destination on `link_page` in points.

#### style

Typography style applied to this span.

#### text

UTF-8 text content of this span.

#### bold

Creates a bold Helvetica span.

#### code

Creates a monospace inline code span with an optional background highlight.

#### dest_link

Creates a clickable named-destination link span.

#### italic

Creates an italic/oblique Helvetica span.

#### link

Creates a clickable underlined hyperlink span.

#### new

Creates a styled rich-text span.

#### page_link

Creates a clickable internal page-jump link span.

#### plain

Creates a plain Helvetica span.

```js
// Fluent builder for constructing and rendering tables.
+ class Table {
    // Underlying table options populated by the builder.
    + options: TableOptions

    // Sets the table border stroke color (`null` disables borders).
    + fn border_color(color: ?Color) Table
    // Sets the table border layout style (`full`, `horizontal`, `outer`, or `none`).
    + fn border_style(style: TableBorderStyle) Table
    // Sets the table border stroke width in points.
    + fn border_width(width: float) Table
    // Sets the body cell text style.
    + fn cell_style(style: TextStyle) Table
    // Sets the default vertical text alignment for body cells.
    + fn cell_valign(valign: VerticalAlign) Table
    // Appends a column definition to the table.
    + fn column(header: String, width: float (0.0), weight: float (1.0), align: TextAlign (TextAlign.left)) Table
    // Appends an auto-width column sized to fit its content.
    + fn column_auto(header: String, align: TextAlign (TextAlign.left)) Table
    // Appends a percentage-width column (`percent` in `0.0..100.0` of total table width).
    + fn column_percent(header: String, percent: float, align: TextAlign (TextAlign.left)) Table
    // Sets the header row background fill color (`null` for transparent).
    + fn header_bg(color: ?Color) Table
    // Sets the header text style.
    + fn header_style(style: TextStyle) Table
    // Creates a new `Table` builder with default styling.
    + static fn new(options: TableOptions (TableOptions{})) Table
    // Sets horizontal and vertical inner cell padding in points.
    + fn padding(x: float, y: float) Table
    // Renders this table into `doc`.
    + fn render(doc: Document) void
    // Enables or disables repeating the header row on continuation pages.
    + fn repeat_header(repeat: bool) Table
    // Appends a data row of cell strings to the table.
    + fn row(cells: Array[String]) Table
    // Sets the even-row background fill color (`null` for transparent).
    + fn row_bg(color: ?Color) Table
    // Enables or disables rendering of the header row.
    + fn show_header(show: bool) Table
    // Sets extra spacing added below the table in points.
    + fn space_after(pt: float) Table
    // Sets the alternating odd-row background fill color (`null` disables striping).
    + fn stripe_bg(color: ?Color) Table
    // Appends a data row of rich `Cell` items supporting per-cell alignment, `colspan`, background fills, and custom `TextStyle` overrides.
    + fn styled_row(cells: Array[Cell]) Table
    // Sets an explicit table width in points (`0.0` fills the document content width).
    + fn width(w: float) Table
}
```

### Table

Fluent builder for constructing and rendering tables.

#### options

Underlying table options populated by the builder.

#### border_color

Sets the table border stroke color (`null` disables borders).

#### border_style

Sets the table border layout style (`full`, `horizontal`, `outer`, or `none`).

#### border_width

Sets the table border stroke width in points.

#### cell_style

Sets the body cell text style.

#### cell_valign

Sets the default vertical text alignment for body cells.

#### column

Appends a column definition to the table.

#### column_auto

Appends an auto-width column sized to fit its content.

#### column_percent

Appends a percentage-width column (`percent` in `0.0..100.0` of total table width).

#### header_bg

Sets the header row background fill color (`null` for transparent).

#### header_style

Sets the header text style.

#### new

Creates a new `Table` builder with default styling.

#### padding

Sets horizontal and vertical inner cell padding in points.

#### render

Renders this table into `doc`.

#### repeat_header

Enables or disables repeating the header row on continuation pages.

#### row

Appends a data row of cell strings to the table.

#### row_bg

Sets the even-row background fill color (`null` for transparent).

#### show_header

Enables or disables rendering of the header row.

#### space_after

Sets extra spacing added below the table in points.

#### stripe_bg

Sets the alternating odd-row background fill color (`null` disables striping).

#### styled_row

Appends a data row of rich `Cell` items supporting per-cell alignment, `colspan`,
background fills, and custom `TextStyle` overrides.

#### width

Sets an explicit table width in points (`0.0` fills the document content width).

```js
// Configuration for rendering a multi-page table via `Document.table`.
+ struct TableOptions {
    // Grid/border stroke color (`null` disables borders).
    + border_color: ?Color
    // Border drawing style (`full`, `horizontal`, `outer`, or `none`).
    + border_style: TableBorderStyle
    // Grid/border stroke width in points.
    + border_width: float
    // Optional per-row rich `Cell` overrides indexed by 0-based row index (populated by `Table.styled_row`).
    + cell_overrides: HashMap[uint, Array[Cell]]
    // Horizontal inner cell padding in points.
    + cell_padding_x: float
    // Vertical inner cell padding in points.
    + cell_padding_y: float
    // Text style for body cells.
    + cell_style: TextStyle
    // Default vertical text alignment for body cells (`top`, `middle`, or `bottom`).
    + cell_valign: VerticalAlign
    // Column definitions.
    + columns: Array[Column]
    // Fill color for the header row (`null` for transparent).
    + header_bg: ?Color
    // Text style for header cells.
    + header_style: TextStyle
    // Whether to repeat the header row automatically at the top of continuation pages.
    + repeat_header: bool
    // Fill color for even-indexed body rows (`null` for transparent).
    + row_bg: ?Color
    // Data rows; each row is an array of cell strings matching `columns`.
    + rows: Array[Array[String]]
    // Whether to render the header row.
    + show_header: bool
    // Extra vertical spacing added below the table in points.
    + space_after: float
    // Alternating fill color for odd-indexed body rows (`null` disables striping).
    + stripe_bg: ?Color
    // Explicit table width in points (`0.0` fills the document's `content_width()`).
    + width: float
}
```

### TableOptions

Configuration for rendering a multi-page table via `Document.table`.

#### border_color

Grid/border stroke color (`null` disables borders).

#### border_style

Border drawing style (`full`, `horizontal`, `outer`, or `none`).

#### border_width

Grid/border stroke width in points.

#### cell_overrides

Optional per-row rich `Cell` overrides indexed by 0-based row index (populated by `Table.styled_row`).

#### cell_padding_x

Horizontal inner cell padding in points.

#### cell_padding_y

Vertical inner cell padding in points.

#### cell_style

Text style for body cells.

#### cell_valign

Default vertical text alignment for body cells (`top`, `middle`, or `bottom`).

#### columns

Column definitions.

#### header_bg

Fill color for the header row (`null` for transparent).

#### header_style

Text style for header cells.

#### repeat_header

Whether to repeat the header row automatically at the top of continuation pages.

#### row_bg

Fill color for even-indexed body rows (`null` for transparent).

#### rows

Data rows; each row is an array of cell strings matching `columns`.

#### show_header

Whether to render the header row.

#### space_after

Extra vertical spacing added below the table in points.

#### stripe_bg

Alternating fill color for odd-indexed body rows (`null` disables striping).

#### width

Explicit table width in points (`0.0` fills the document's `content_width()`).

```js
// A byte range referencing a wrapped line inside an input UTF-8 byte slice.
+ struct TextRange {
    // `true` when this line terminates its paragraph (used to skip justifying the last line).
    + is_paragraph_end: bool
    // Byte length of the line slice.
    + length: uint
    // Byte offset from the start of the input slice.
    + start: uint

    // Returns the zero-copy subslice of `text` covered by this range.
    + fn slice(text: local &[u8]) local &[u8]
}
```

### TextRange

A byte range referencing a wrapped line inside an input UTF-8 byte slice.

#### is_paragraph_end

`true` when this line terminates its paragraph (used to skip justifying the last line).

#### length

Byte length of the line slice.

#### start

Byte offset from the start of the input slice.

#### slice

Returns the zero-copy subslice of `text` covered by this range.

```js
// Styling options for rendered text.
+ struct TextStyle {
    // Horizontal alignment within the target box.
    + align: TextAlign
    // Extra horizontal character spacing (`Tc`) in points.
    + char_spacing: float
    // Text fill color.
    + color: Color
    // Optional embedded TrueType (`.ttf`) font handle for full Unicode rendering.
    + custom_font: ?FontRef
    // Standard PDF Type1 font to use when `custom_font` is `null`.
    + font: Font
    // Enables TrueType `kern` pair kerning when using an embedded `custom_font`.
    + kerning: bool
    // Line height multiplier applied to `size`.
    + line_height: float
    // Fill opacity (`0.0..1.0`).
    + opacity: float
    // Font size in points.
    + size: float
    // Draws a strikethrough line through the text.
    + strikethrough: bool
    // Draws an underline beneath the text.
    + underline: bool
}
```

### TextStyle

Styling options for rendered text.

#### align

Horizontal alignment within the target box.

#### char_spacing

Extra horizontal character spacing (`Tc`) in points.

#### color

Text fill color.

#### custom_font

Optional embedded TrueType (`.ttf`) font handle for full Unicode rendering.

#### font

Standard PDF Type1 font to use when `custom_font` is `null`.

#### kerning

Enables TrueType `kern` pair kerning when using an embedded `custom_font`.

#### line_height

Line height multiplier applied to `size`.

#### opacity

Fill opacity (`0.0..1.0`).

#### size

Font size in points.

#### strikethrough

Draws a strikethrough line through the text.

#### underline

Draws an underline beneath the text.

```js
// Configuration for diagonal page watermarks rendered via `Page.watermark` or `DocumentOptions.watermark_text`.
+ struct WatermarkOptions {
    // Rotation angle in degrees clockwise (default `-45.0` slopes bottom-left to top-right).
    + angle: float
    // Text color.
    + color: Color
    // Optional embedded TrueType font handle.
    + custom_font: ?FontRef
    // Standard PDF Type1 font when `custom_font` is `null`.
    + font: Font
    // Fill opacity (`0.0..1.0`).
    + opacity: float
    // Font size in points.
    + size: float
}
```

### WatermarkOptions

Configuration for diagonal page watermarks rendered via `Page.watermark` or `DocumentOptions.watermark_text`.

#### angle

Rotation angle in degrees clockwise (default `-45.0` slopes bottom-left to top-right).

#### color

Text color.

#### custom_font

Optional embedded TrueType font handle.

#### font

Standard PDF Type1 font when `custom_font` is `null`.

#### opacity

Fill opacity (`0.0..1.0`).

#### size

Font size in points.
