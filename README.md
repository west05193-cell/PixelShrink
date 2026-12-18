# PixelShrink

Free, responsive image compressor, resizer and converter. Built as a static website for GitHub Pages.

## Features
- Batch image compression with adjustable quality
- Approximate target file size for JPEG and WebP
- Image resizing with optional aspect-ratio lock
- JPG, PNG and WebP conversion
- Before/after file-size information and individual downloads
- Browser-only processing: images are not sent to a server
- Responsive layout, SEO metadata, sitemap and legal pages

## Deploy with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main**, folder **/(root)**, then click **Save**.
4. Wait for GitHub Pages to publish the site.

Your site URL will be: https://west05193-cell.github.io/PixelShrink/

## Privacy and limitations
All image decoding, resizing and encoding run locally in the visitor's browser. The optional Google Fonts stylesheet requests fonts from Google; no image data is sent there. Target sizes are best-effort, not guaranteed exact. PNG encoding is lossless and does not use the lossy target-size search. Animated GIFs may be flattened by browser canvas processing.

## Local preview
Open `index.html` in a modern browser, or serve this folder with any static web server.
