# How should I parse it?

A tiny, single-page tool that tells you whether a PDF needs OCR — and then
points you at the right parser for the job. Everything runs locally in the
browser via [`@llamaindex/liteparse-wasm`][liteparse-wasm]. No uploads, no
server.

## What it does

1. **Drop a PDF.** The file never leaves your browser.
2. **Pre-flight analysis.** Runs `LiteParse.isComplex()` over every page and
   reports per-page stats:
   - whether OCR is needed
   - text length, text coverage, image coverage
   - the reasons that flipped the "needs OCR" bit
3. **Recommendation.** Based on the result, the page suggests one of:
   - ✅ **No OCR needed** → parse the file in-browser with LiteParse and view
     the output as Markdown, Plain Text, or JSON (with bounding boxes).
   - ⚠️ **OCR needed** → punt to a hosted parser with OCR + layout models, such
     as [**LlamaParse**](https://cloud.llamaindex.ai). A "Try LiteParse anyway"
     escape hatch is still available.
4. **Clear.** A full-width Clear button at the bottom resets the loaded
   document and all output.

## Running it

It's one static file. Any of these works:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .

# Or just open it
open index.html
```

Then visit <http://localhost:8000>.

## How it's built

- Pure HTML + CSS + a single `<script type="module">` block.
- WASM and the JS shim are pulled straight from jsDelivr:
  - `https://cdn.jsdelivr.net/npm/@llamaindex/liteparse-wasm@2.2.1/`
- No build step, no dependencies, no framework.

## Related

- [LiteParse on GitHub](https://github.com/run-llama/liteparse)
- [`@llamaindex/liteparse-wasm` on npm][liteparse-wasm]
- [LlamaParse / LlamaCloud](https://cloud.llamaindex.ai)

[liteparse-wasm]: https://www.npmjs.com/package/@llamaindex/liteparse-wasm
