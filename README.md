# webptools

Browser-based WebP metadata and lossless predictor inspector.

**[Open the tool](https://zeroone3010.github.io/webptools/)**

## Features

- Identify image formats by their actual bytes, including lossy VP8, lossless VP8L and animated WebP.
- Inspect WebP dimensions, alpha flags, RIFF chunks, byte offsets, sizes, animation frame codecs, durations and loop count.
- Extract actual VP8L predictor assignments without re-encoding.
- Display original image, color-coded predictor map and adjustable overlay.
- Tap blocks to inspect predictor numbers; export PNGs and JSON.
- Report absent predictor transforms and account for preceding palette packing.
- Encode supported static WebP, PNG, JPEG and BMP images as new lossless WebP files, using jSquash/libwebp WebAssembly.
- Keep input metadata separate from newly encoded predictor data.

## Pixel preprocessing

- Count unique decoded RGBA colors.
- Clean microscopic color noise throughout the image using a neighborhood-aware, existing-color filter with adjustable radius, RGB tolerance, minimum agreement and passes. Alpha is preserved; no new colors are introduced.
- Reduce colors with weighted median-cut quantization (2–256 colors, no dithering).
- Combine or reset edits, then encode the result as lossless WebP.
- Compare edited and unedited lossless sizes and inspect the actual color-indexing transform.

These optional operations alter the decoded pixels; lossless encoding preserves the edited image rather than the original. Pixel editing and color counting run in a Web Worker and are limited to 4,194,304 pixels. The original input file remains unchanged. Initial tests covered palette reduction and seven neighborhood cleanup cases, including isolated noise, contrasting edges, alpha boundaries, near-color clusters, clipped neighborhoods, zero tolerance and mode stability. Mobile UI testing remains outstanding.

## Automatic optimization

- Lossless, lossy or combined search from original decoded pixels.
- Quick/extended fixed-quality search: 15/28 lossless, 54/308 lossy, or 69/336 combined encodes.
- Lossy qualities: 0, 10, 30, 50, 70, 90 (quick); 0, 5, 10, 20, 30, 45, 60, 70, 80, 90, 100 (extended). All use method 6.
- Byte-budget searches add a native target-size trial (six passes) per lossy preprocessing recipe. Target sizes are approximate; recommendations check actual output bytes.
- Try palette reduction, neighborhood cleanup and both operation orders. Reuse prepared pixels across quality settings.
- Decode every encoded WebP before measuring RMS color error on black and white backgrounds.
- Choose smallest bytes within an error limit, or lowest error within a byte limit. Use the original input size as a budget with one click.
- Responsive result cards with inline press-and-hold comparison, direct download, previous/next navigation, sorting, and optional display of dominated results.
- Retain unprocessed encodes and size/error trade-offs per codec. Stop between operations and retain completed results. Inspect transforms separately.

The original is excluded from automatic recommendations so the search identifies newly generated alternatives. The optimizer is a bounded heuristic, not a proof of global optimality. RMS error is not a perceptual guarantee. Preprocessing and error measurement run in a worker; encoding uses the browser main thread, so the interface may temporarily pause. Keep the page open. The 4-megapixel editing limit applies. Search-plan, encoder-option, syntax and DOM-reference checks passed; end-to-end browser testing and native target-size behavior remain unverified.

## Privacy and dependencies

Image processing is local. The conversion feature loads a pinned jSquash encoder from esm.sh and its WebAssembly binary from jsDelivr on demand. No image bytes are uploaded. An internet connection may be needed for conversion.

## Scope

Preview and predictor inspection are limited to 16 megapixels and 64 MiB input files. Conversion is of browser-decoded pixels, not original file metadata or original hidden RGB samples. Animated images are not converted. The parser reads transform data, while the browser decodes the main image.

The implementation follows [RFC 9649](https://www.rfc-editor.org/rfc/rfc9649.html). Initial predictor parser checks covered six fixtures, and metadata checks covered lossless, lossy and animated WebP headers plus JPEG identification. Browser UI and conversion integration still need end-to-end testing.

## Deployment

GitHub Pages: deploy from main, root directory. No build workflow is needed.
