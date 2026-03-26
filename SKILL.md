---
name: HalfPagePrinter
description: >-
  Create half-sheet label PDFs for printing shipping labels on half-page sticker paper.
  Use when the user wants to print shipping labels, return labels, or any images onto
  half-sheet label paper (e.g., Avery 18126). Takes 1-2 image or PDF files and arranges
  them on a US Letter page — one per half — so labels don't cross the perforation.
  Trigger on: "half sheet", "shipping label", "print label", "half page print",
  "label paper", "sticker paper", or when the user wants to combine two images onto
  one printable page split in half.
---

# HalfPagePrinter

Create half-sheet label PDFs from images or PDF files. This replicates the functionality of the HalfPagePrinter iOS app as a CLI workflow.

## What This Solves

Return/shipping labels from Amazon, UPS, FedEx, etc. are often full-page PDFs with the label awkwardly positioned. Printing on half-sheet sticker paper (like Avery 18126) means the label crosses the perforation — wasting paper or making it unusable.

This skill crops out just the label and places it neatly on **one half** of a US Letter page, leaving the other half for a second label.

## Workflow

### Step 1: Gather Input Files

Ask the user for 1 or 2 source files. Each source can be:

- An **image file** (PNG, JPG, TIFF, etc.)
- A **PDF file** (will be rendered to an image)

The user may provide:

- File paths on disk
- A description of where files are ("the PDF on my desktop", "in ~/Downloads")

If the user provides only 1 file, place it on the **top half** and leave the bottom half blank.

### Step 2: Convert PDFs to Images

If a source file is a PDF:

1. Check how many pages it has
2. If multi-page, ask the user which page contains the label
3. Render that page to a high-resolution image (200 DPI minimum)

Use this Python approach with macOS-native Quartz:

```python
import Quartz
from CoreGraphics import *

def render_pdf_page(pdf_path, page_number=0, scale=2.0):
    """Render a PDF page to a PNG image using macOS Quartz."""
    url = Quartz.CFURLCreateFromFileSystemRepresentation(None, pdf_path.encode(), len(pdf_path.encode()), False)
    pdf_doc = Quartz.CGPDFDocumentCreateWithURL(url)
    page = Quartz.CGPDFDocumentGetPage(pdf_doc, page_number + 1)  # 1-indexed
    page_rect = Quartz.CGPDFPageGetBoxRect(page, Quartz.kCGPDFMediaBox)

    width = int(page_rect.size.width * scale)
    height = int(page_rect.size.height * scale)

    cs = Quartz.CGColorSpaceCreateDeviceRGB()
    ctx = Quartz.CGBitmapContextCreate(None, width, height, 8, width * 4, cs, Quartz.kCGImageAlphaPremultipliedLast)

    Quartz.CGContextSetRGBFillColor(ctx, 1, 1, 1, 1)
    Quartz.CGContextFillRect(ctx, Quartz.CGRectMake(0, 0, width, height))
    Quartz.CGContextScaleCTM(ctx, scale, scale)
    Quartz.CGContextDrawPDFPage(ctx, page)

    image = Quartz.CGBitmapContextCreateImage(ctx)
    out_url = Quartz.CFURLCreateFromFileSystemRepresentation(None, output_path.encode(), len(output_path.encode()), False)
    dest = Quartz.CGImageDestinationCreateWithURL(out_url, "public.png", 1, None)
    Quartz.CGImageDestinationAddImage(dest, image, None)
    Quartz.CGImageDestinationFinalize(dest)
```

**Fallback** if Quartz is unavailable: use `sips` to convert, or install Pillow + pymupdf:

```bash
python3 -c "import fitz; doc=fitz.open('input.pdf'); page=doc[0]; pix=page.get_pixmap(dpi=200); pix.save('page.png')"
```

### Step 3: Smart Label Extraction

Shipping label PDFs often contain more than just the label — instructions, drop-off locations, packing slips, etc. Before basic whitespace cropping, visually inspect and intelligently extract just the label.

**Always do this for PDF sources:**

1. Render the PDF page to a temp PNG (from Step 2)
2. **Visually inspect** the rendered image using the `Read` tool to see the layout
3. Identify the label region vs. non-label content:
   - **Side-by-side layout** (e.g., FedEx): label on the left, instructions/drop-off locations on the right → crop to the left portion only (~50-55% width)
   - **Stacked layout**: label on top, instructions/footer below → find the horizontal whitespace gap and crop above it
   - **Full-page label** (e.g., UPS, USPS): the label fills the page → just auto-crop whitespace

**How to detect layout type:**

```python
from PIL import Image
import numpy as np

def analyze_layout(image_path):
    """Analyze a rendered label page to find the label region."""
    img = Image.open(image_path).convert("RGB")
    arr = np.array(img)
    threshold = 240
    mask = np.any(arr < threshold, axis=2)

    # Row density: fraction of non-white pixels per row
    row_density = np.mean(mask, axis=1)

    # Column density: fraction of non-white pixels per column
    col_density = np.mean(mask, axis=0)

    # Detect horizontal gap (label above, instructions below)
    mid = arr.shape[0] // 2
    gap_start = None
    h_gap_row = None
    for y in range(mid, arr.shape[0]):
        if row_density[y] < 0.02:
            if gap_start is None:
                gap_start = y
        else:
            if gap_start is not None and (y - gap_start) > 15:
                h_gap_row = gap_start
                break
            gap_start = None

    # Detect vertical split (label left, instructions right)
    mid_x = arr.shape[1] // 2
    # Check if right half has significantly less content than left
    left_density = np.mean(mask[:, :mid_x])
    right_density = np.mean(mask[:, mid_x:])

    return {
        "h_gap_row": h_gap_row,        # Row where horizontal gap starts (or None)
        "left_density": left_density,
        "right_density": right_density,
        "width": arr.shape[1],
        "height": arr.shape[0],
    }
```

**Cropping strategy based on analysis + visual inspection:**

- If there's a clear horizontal gap → crop to rows above the gap
- If the right side is a distinct instructions column → crop to the left ~55% of the image
- Both can apply simultaneously (e.g., label top-left, instructions top-right, footer below)
- When in doubt, use the visual inspection to decide — the `Read` tool shows you exactly what the user will get

### Step 4: Auto-Crop Whitespace

After smart extraction (or for plain images), trim remaining whitespace borders:

```python
from PIL import Image
import numpy as np

def auto_crop(image_path, output_path, threshold=240, padding=20):
    """Auto-crop whitespace from an image, keeping some padding."""
    img = Image.open(image_path).convert("RGB")
    arr = np.array(img)
    mask = np.any(arr < threshold, axis=2)
    rows = np.any(mask, axis=1)
    cols = np.any(mask, axis=0)
    rmin, rmax = np.where(rows)[0][[0, -1]]
    cmin, cmax = np.where(cols)[0][[0, -1]]
    # Add padding
    rmin = max(0, rmin - padding)
    rmax = min(arr.shape[0], rmax + padding)
    cmin = max(0, cmin - padding)
    cmax = min(arr.shape[1], cmax + padding)
    cropped = img.crop((cmin, rmin, cmax, rmax))
    cropped.save(output_path)
```

If Pillow/numpy aren't available, use `sips` for manual crop:

```bash
sips --cropToHeightWidth H W --cropOffset Y X input.png --out cropped.png
```

### Step 5: Generate the Half-Sheet PDF

Create a US Letter PDF (612 × 792 points = 8.5" × 11") with:

- **Top half**: First image, centered and scaled to fit within 612 × 396 points (with 30pt padding)
- **Bottom half**: Second image (if provided), centered and scaled to fit within 612 × 396 points (with 30pt padding)
- White background

Use this Python script with macOS Quartz (no dependencies needed):

```python
import Quartz
from CoreGraphics import *

def create_half_sheet_pdf(output_path, top_image_path=None, bottom_image_path=None):
    """Create a US Letter PDF with images in top and bottom halves."""
    page_width = 612.0   # 8.5 inches
    page_height = 792.0  # 11 inches
    half_height = page_height / 2.0
    padding = 30.0

    # Create PDF context
    rect = Quartz.CGRectMake(0, 0, page_width, page_height)
    url = Quartz.CFURLCreateFromFileSystemRepresentation(None, output_path.encode(), len(output_path.encode()), False)
    pdf_ctx = Quartz.CGPDFContextCreateWithURL(url, rect, None)

    Quartz.CGContextBeginPage(pdf_ctx, rect)

    # White background
    Quartz.CGContextSetRGBFillColor(pdf_ctx, 1, 1, 1, 1)
    Quartz.CGContextFillRect(pdf_ctx, rect)

    def draw_image_in_rect(ctx, image_path, target_rect):
        """Draw an image centered and scaled-to-fit within target_rect."""
        if not image_path:
            return
        img_url = Quartz.CFURLCreateFromFileSystemRepresentation(None, image_path.encode(), len(image_path.encode()), False)
        img_src = Quartz.CGImageSourceCreateWithURL(img_url, None)
        if not img_src:
            return
        image = Quartz.CGImageSourceCreateImageAtIndex(img_src, 0, None)
        if not image:
            return

        img_w = Quartz.CGImageGetWidth(image)
        img_h = Quartz.CGImageGetHeight(image)

        # Available area (with padding)
        avail_w = target_rect.size.width - 2 * padding
        avail_h = target_rect.size.height - 2 * padding

        # Scale to fit
        scale = min(avail_w / img_w, avail_h / img_h)
        draw_w = img_w * scale
        draw_h = img_h * scale

        # Center in target rect
        draw_x = target_rect.origin.x + (target_rect.size.width - draw_w) / 2
        draw_y = target_rect.origin.y + (target_rect.size.height - draw_h) / 2

        draw_rect = Quartz.CGRectMake(draw_x, draw_y, draw_w, draw_h)
        Quartz.CGContextDrawImage(ctx, draw_rect, image)

    # Top half (in PDF coordinates, y=0 is bottom, so top half is y=396..792)
    top_rect = Quartz.CGRectMake(0, half_height, page_width, half_height)
    draw_image_in_rect(pdf_ctx, top_image_path, top_rect)

    # Bottom half (y=0..396)
    bottom_rect = Quartz.CGRectMake(0, 0, page_width, half_height)
    draw_image_in_rect(pdf_ctx, bottom_image_path, bottom_rect)

    Quartz.CGContextEndPage(pdf_ctx)
    Quartz.CGContextRelease(pdf_ctx)

    print(f"PDF saved to: {output_path}")
```

### Step 6: Output and Print

After generating the PDF:

1. **Tell the user** the output file path
2. **Open in Preview**: `open output.pdf`
3. **Always ask**: "Would you like me to print this?" — wait for confirmation before printing
4. **Print on confirmation**: `lpr -o media=Letter output.pdf`

### Output Location

Save the PDF to the user's Desktop by default:

```
~/Desktop/half_sheet_label.pdf
```

If a file already exists there, append a timestamp:

```
~/Desktop/half_sheet_label_20260326_143022.pdf
```

## Important Notes

- **Page size**: Always US Letter (8.5" × 11" / 612 × 792 points)
- **Image scaling**: Scale to fit (maintain aspect ratio), never stretch
- **Centering**: Images are centered in their respective half
- **Padding**: 30 points on all sides within each half
- **Background**: Always white
- **Orientation**: Portrait (matching half-sheet label paper orientation)
- **DPI for PDF rendering**: Use 2x scale (effectively ~144 DPI) minimum; 200 DPI preferred
- Prefer macOS-native Quartz/CoreGraphics Python bindings (no pip install needed)
- Fall back to Pillow + reportlab if Quartz bindings aren't available
- Always confirm the output looks correct before printing

## Quick Reference

| Input              | Action                                       |
| ------------------ | -------------------------------------------- |
| 1 image            | Place on top half, bottom half blank         |
| 2 images           | Top half + bottom half                       |
| 1 PDF              | Render page to image, then place on top half |
| 2 PDFs             | Render each, place on top + bottom           |
| Mix of image + PDF | Convert PDF to image, place both             |

## Example Invocations

- "Print this shipping label on half sheet paper" → ask for the file, auto-crop, generate PDF
- "I have two return labels to print" → ask for both files, generate PDF with both
- "Make a half sheet from this PDF" → render PDF page, crop label, generate half-sheet PDF
- "/HalfPagePrinter ~/Downloads/return_label.pdf" → process the provided file directly
