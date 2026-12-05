# webptools

Browser-only inspector for static lossless WebP (VP8L) predictor maps.

Open https://zeroone3010.github.io/webptools/ and choose an existing WebP file, or try the built-in sample.

## Features

- Extract actual predictor assignments from the compressed bitstream, without re-encoding.
- Display the original, color-coded predictor map and adjustable overlay.
- Tap blocks to inspect predictor numbers; export PNGs and JSON.
- Report absent predictor transforms and account for preceding palette packing.
- Inspect transform metadata.

All image processing is local. No dependencies, backend or build step.

## Scope

Static VP8L files up to 16 megapixels and 64 MiB. Lossy and animated WebP are not supported. The parser reads the transform section, while the browser decodes the main image. This is an experimental inspector, not a complete bitstream validator.

The implementation follows [RFC 9649](https://www.rfc-editor.org/rfc/rfc9649.html). Initial parser checks covered six fixtures, including non-square images, multi-region maps and palette-only images. Browser UI and broad decoder conformance still need testing.

## Deployment

GitHub Pages: deploy from main, root directory. No build workflow is needed.
