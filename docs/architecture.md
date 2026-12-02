# Architecture

## Request flow

1. The browser posts the file to `POST /` as the multipart field `doc`.
2. The UI holds the upload in memory and never writes it to disk. It accepts one file of up to `MAX_UPLOAD_BYTES`.
3. When a file's bytes form a WebP image, the UI converts it to PNG with sharp, whatever type the browser reported. It refuses a WebP image larger than `MAX_WEBP_PIXELS` with `413`.
4. The UI sends the file to Tika as `PUT /tika/json/body`. Its `Content-Type` is `image/png` for a converted WebP image. Otherwise it is the type that the browser reported, or `application/octet-stream` when the browser did not report one.
5. Tika picks a parser, runs OCR where its configuration asks for it, and returns text and metadata as JSON.
6. The UI takes the text from `tk:content` and the content type from `Content-Type`, and shows `image/webp` for a converted WebP image. It takes the language from `tk:detected-language` only when Tika rates its confidence as `HIGH` or `MEDIUM`.
7. The UI collapses each run of four or more whitespace characters into a paragraph break, and renders the text into the page.

Conversion is a plain form post, and the UI renders the result on the server. The browser script adds drag and drop, an upload size check, and copy, download and read-aloud actions.

## OCR

Tika's image parsers send JPEG, PNG, TIFF, GIF and BMP images to Tesseract, the engine that `text-recognizers` names. The UI converts WebP images to PNG before it sends them, because Tika's WebP parser reads only metadata and does not call Tesseract. GDAL skips all six image types. Left to GDAL, an image returns its temporary file path and size instead of its text. PDFs go to the PDF parser, which reads the text layer and runs OCR on any page that has little or no text. A scanned PDF returns text as well as a digital one. [Configuration](configuration.md#parser-configuration) lists the settings.

## Forked parsers and back-pressure

Tika 4 parses each document in a forked JVM. A file that crashes a parser or exhausts its heap takes down that fork, and the server keeps running. `pipes.numClients` sets the number of forks, which is the number of documents that one server pod parses at once.

When every fork stays busy for longer than `pipes.maxWaitForClientMillis`, Tika answers `429` with a `Retry-After` header. The UI copies the header onto its own response and reports a busy converter, not an unreadable file. When a fork runs out of memory or time, Tika answers `503`. The UI reports that the converter ran out of time or memory on that file. [Usage](usage.md#error-messages) lists every message.

## Security controls

- The UI sends a Content Security Policy with a fresh nonce on every response. Every script is external and carries the nonce, every style lives in a stylesheet, and the page loads nothing from another origin.
- The UI escapes every value it renders, including the file name and the extracted text.
- The UI validates the `Host` header before it builds canonical and sitemap URLs from it, which stops a forged header from injecting markup. `CANONICAL_ORIGIN` replaces the header entirely.
- Error pages show a fixed message for each failure. Internal error detail stays in the log.
- Both containers run as UID 10001 with a read-only root filesystem, the `RuntimeDefault` seccomp profile, and every Linux capability dropped. Neither pod mounts a service account token.
- A NetworkPolicy admits traffic to the UI on port 8080 only. It lets the UI reach DNS and the Tika server on port 8070, and nothing else.
- The Tika server does not have a NetworkPolicy of its own.
