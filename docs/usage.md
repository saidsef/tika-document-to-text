# Usage

## Web UI

The UI serves a single page at `/`.

1. Choose a file, or drop one on the upload panel. The panel states the upload limit, and the page refuses a larger file before it uploads anything. An image shows a preview.
2. Select **Convert**, or press Ctrl or Cmd + Enter. The panel shows how long the conversion has been running. Large scanned files can take several minutes.
3. Read the result in the **Extracted text** panel. Its header shows the file name, the detected content type and, when Tika is confident, the detected language.

The text panel offers these actions:

| Action | Effect |
|---|---|
| Copy | Copies the text to the clipboard. If the browser blocks clipboard access, the page selects the text instead. |
| Download | Saves the text as a `.txt` file named after the source file and the current time. |
| Clear | Empties the panel. |
| Read aloud | Reads the selected text, or the whole panel when nothing is selected, in a voice that the browser provides. Pause, Resume and Stop control playback. |

The read-aloud controls appear only in browsers that offer speech synthesis voices. The word and character counts follow any edits to the text. The **Theme** menu switches between light, dark and system colours.

## Command line

The UI accepts the multipart upload that its own page sends, with the file in a field named `doc`:

```shell
curl --fail-with-body -F "doc=@/path/to/document.pdf" http://localhost:8080/
```

The UI answers with the HTML page that a browser would render. The extracted text sits, HTML-escaped, inside the `<textarea id="text">` element. The HTTP status reports any failure, and `--fail-with-body` makes curl exit with an error on a failure while it still prints the page.

Workloads inside the cluster that need JSON can call the Tika server directly with `PUT /tika/json/body` on the `tika-server` Service, port 8070:

```shell
curl -T /path/to/document.pdf http://tika-server.web:8070/tika/json/body
```

Tika enables only the endpoints that `server.endpoints` lists in its [parser configuration](configuration.md#parser-configuration). Tika does not run OCR on WebP images. Convert a WebP image to PNG before sending it to Tika directly.

## Error messages

The UI shows every failure on the page and returns a status code that matches it.

| Status | Message | Cause |
|---|---|---|
| 400 | Choose a document to convert. | The request did not carry a file in the `doc` field. |
| 413 | That file is too large to convert. | The upload exceeds `MAX_UPLOAD_BYTES`, a WebP image exceeds `MAX_WEBP_PIXELS`, or Tika returned `413`. |
| 422 | No text could be read from this file. | Tika returned `422` or parsed the file without finding any text, or the UI could not decode a WebP image. |
| 429 | The converter is busy right now. Try again in a moment. | Every forked Tika parser was busy. The response carries the `Retry-After` header from Tika. |
| 502 | The converter ran out of time or memory on this file. | A forked Tika parser ran out of time or memory, and Tika returned `503`. |
| 502 | Tika could not read this file (HTTP *n*). | Tika returned another error status. |
| 502 | The converter returned a response this app could not read. | Tika returned a body that is not valid JSON. |
| 502 | Tika could not read this file. | Tika reported a parser exception and did not return any text. |
| 504 | Conversion timed out. | Tika sent nothing for `TIKA_TIMEOUT_MS` milliseconds. |
| 500 | Something went wrong converting that file. | Any other error. The UI logs the detail and keeps it off the page. |

[Architecture](architecture.md#forked-parsers-and-back-pressure) explains the `429` and `503` responses from Tika. [Operations](operations.md#troubleshooting) lists the usual fixes.
