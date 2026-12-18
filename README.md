# PhotoResize Studio — by AppDG

Browser-based photo crop, resize, and export tool.

## Features
- Local photo processing; images are not uploaded to an application server.
- Flexible crop frame: move the selection and drag each edge or corner independently.
- Dimensions in pixels (px), centimeters (cm), or millimeters (mm).
- DPI-aware conversion between physical dimensions and pixels.
- PNG, JPG/JPEG, and PDF export.
- PNG pHYs and JPEG JFIF resolution metadata are written using the selected DPI.
- PDF page dimensions are calculated from output pixels and selected DPI.
- Optional target file size for JPEG, approached by adjusting encoding quality.
- High-quality browser canvas resampling; original upload is never overwritten.

## Use
Open the GitHub Pages site, choose a photo, adjust crop and output requirements, click **Buat foto**, then download the result.

## Important limitations
- Processing is performed in the browser. Very large output dimensions are limited to 100 megapixels and 16,000 pixels per side to avoid exhausting device memory.
- A requested file size is an approximate target, not a guarantee. If the target is too small to achieve at the minimum supported JPEG quality, the app reports that limitation. PNG is lossless and cannot be forced to an arbitrary small file size without changing its content or palette.
- Upscaling increases pixel dimensions but cannot recreate detail absent from the source.
- PDF export uses the jsPDF library from cdnjs and therefore needs an internet connection when that library is not cached.
- The application does not alter the uploaded source file. Resizing/cropping occurs only in a separate output canvas.

## Stack
Vanilla HTML, CSS, and JavaScript; Canvas API; jsPDF (open-source, loaded from CDN).
