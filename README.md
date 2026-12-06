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

- Lossless, lossy or combined search from the original decoded pixels.
- Quick/extended search: 15/28 lossless, 27/140 lossy, or 42/168 combined encodes.
- Lossy quality settings: 90, 80, 70 (quick); 100, 90, 80, 70, 60 (extended). All encodes use method 6.
- Try palette reduction, neighborhood cleanup and both operation orders. Reuse prepared pixels across quality settings.
- Decode every encoded WebP before measuring actual RMS color error on black and white backgrounds, including transparency.
- Choose smallest bytes within an error limit, or lowest error within a byte limit. Use the original input size as a budget with one click.
- Show the original file as a reference, plus actual compressed sizes and color counts before and after encoding.
- Retain unprocessed encodes and size/error trade-offs per codec for preview and download. Stop between operations and retain completed results.

The original is excluded from automatic recommendations so the search identifies newly generated alternatives. The optimizer is a bounded heuristic, not a proof of global optimality. RMS error is not a perceptual guarantee. Preprocessing and error measurement run in a worker; encoding uses the browser main thread, so the interface may briefly pause. Keep the page open. The 4-megapixel editing limit applies. Search-plan, metric, ranking, syntax and DOM-reference checks passed; end-to-end browser testing is outstanding.

## Privacy and dependencies

Image processing is local. The conversion feature loads a pinned jSquash encoder from esm.sh and its WebAssembly binary from jsDelivr on demand. No image bytes are uploaded. An internet connection may be needed for conversion.

## Scope

Preview and predictor inspection are limited to 16 megapixels and 64 MiB input files. Conversion is of browser-decoded pixels, not original file metadata or original hidden RGB samples. Animated images are not converted. The parser reads transform data, while the browser decodes the main image.

The implementation follows [RFC 9649](https://www.rfc-editor.org/rfc/rfc9649.html). Initial predictor parser checks covered six fixtures, and metadata checks covered lossless, lossy and animated WebP headers plus JPEG identification. Browser UI and conversion integration still need end-to-end testing.

## Deployment

GitHub Pages: deploy from main, root directory. No build workflow is needed.
