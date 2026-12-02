# Configuration

## UI environment variables

The UI reads these variables when it starts.

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8080` | Port the UI listens on. |
| `HOST` | `server` | Hostname of the Tika server. The Deployment sets `tika-server`. |
| `HOST_PORT` | `8070` | Port of the Tika server. |
| `PROTOCOL` | `http` | Scheme of the outbound call to Tika. Set `https` when Tika serves TLS. Inbound TLS ends at the ingress. |
| `TIKA_TIMEOUT_MS` | `500000` | Milliseconds of silence from Tika before the UI abandons a conversion with `504`. |
| `MAX_UPLOAD_BYTES` | `52428800` | Largest upload the UI accepts, 50 MB. |
| `MAX_WEBP_PIXELS` | `25000000` | Largest WebP image, in pixels, that the UI converts to PNG for Tika. A larger image returns `413`. Each decoded pixel takes up to 4 bytes of UI memory. |
| `CANONICAL_ORIGIN` | request host | Absolute origin for canonical, Open Graph and sitemap URLs, such as `https://tika.example.com`. Set it on a public site. |

Without `CANONICAL_ORIGIN`, the UI derives its origin from the `Host` header of each request, and ignores a malformed header. `/sitemap.xml` returns `404` when the UI does not have an origin.

## Limits and timeouts

Three layers bound each conversion, and their limits need to nest:

- `MAX_UPLOAD_BYTES` should not exceed `server.maxRequestSizeBytes` in the Tika configuration. A larger UI limit lets through files that Tika then rejects with `413`.
- `TIKA_TIMEOUT_MS` should exceed `totalTaskTimeoutMillis` in the Tika configuration. Tika then gives up first, and its own error reaches the browser.
- Ingress and HTTPRoute timeouts should exceed `TIKA_TIMEOUT_MS`. The proxy then never cuts off a conversion that the UI is still waiting for.

## Tika server image

[`function/Dockerfile.server`](https://github.com/saidsef/tika-document-to-text/blob/main/function/Dockerfile.server) builds on the upstream `apache/tika` full image and adds:

- every Tesseract language pack
- JBIG2 and JPEG 2000 codecs, which PDF parsing needs for some scanned documents
- Tika's SQLite3, NLP and scientific parser packages
- the Prometheus JMX exporter agent

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8070` | Port Tika listens on. |
| `PORT_METRICS` | `7072` | Port of the Prometheus JMX exporter. |
| `POD_IP` | `127.0.0.1` | Address Tika binds. The Deployment sets the pod IP. Set `0.0.0.0` to reach the container through a published Docker port. |

The `ENTRYPOINT` sets the heap size and garbage collector of the server JVM. It sends the garbage collection log to standard output, which keeps it out of the `/tmp` volume.

## Parser configuration

[`function/tika-config.json`](https://github.com/saidsef/tika-document-to-text/blob/main/function/tika-config.json) configures the parsers and the server. The image copies it to `/opt/tika/tika-config.json`, and the entrypoint passes that path with `--config`.

| Setting | Effect |
|---|---|
| `gdal-parser._mime-exclude` | Image types that GDAL skips, which leaves them to the image parsers and Tesseract. |
| `pdf-parser.ocr.strategy` | `AUTO` runs OCR on a page only when the page has little or no text. Scanned PDFs return their OCR text, and digital PDFs return their text layer. |
| `pdf-parser.ocr.dpi` | Resolution of the page images that OCR reads. |
| `pdf-parser.extractInlineImages` | `false` keeps images embedded in a page out of OCR. OCR already reads the rendered page, and a scanned page would otherwise return its text twice. |
| `engines.tesseract.tesseract-ocr-parser.language` | Tesseract language. Join several with `+`, such as `eng+fra`. |
| `engines.tesseract.tesseract-ocr-parser.timeoutMillis` | Time limit for OCR of one image. |
| `text-recognizers` | OCR engines that the image parsers and the PDF parser send images to. `tesseract` names the engine under `engines`. |
| `metadata-filters` | `charsoup-metadata-filter` adds the detected language and its confidence to the metadata. |
| `parse-context.timeout-limits.totalTaskTimeoutMillis` | Time limit for one whole parse. |
| `pipes.numClients` | Number of forked parser JVMs, which is the number of documents one server parses at once. |
| `pipes.maxWaitForClientMillis` | Time a request waits for a free parser before Tika answers `429`. |
| `pipes.forkedJvmArgs` | Heap and garbage collector flags of each forked parser JVM. |
| `server.maxRequestSizeBytes` | Largest request body Tika accepts. |
| `server.endpoints` | REST endpoints that Tika enables. Every other endpoint answers `404`. |
