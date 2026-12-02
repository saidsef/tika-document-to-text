# Document to Text

Document to Text extracts plain text and metadata from PDF, Word, Excel, PowerPoint, OpenDocument, HTML, e-mail and image files. A small Express web app takes the upload and passes it to an [Apache Tika](https://tika.apache.org/) server. Tika reads scanned pages and images with Tesseract OCR and detects the language of the text.

The project ships two container images and the Kubernetes manifests that run them. CI builds both images for `linux/amd64` and `linux/arm64` and publishes them to `ghcr.io/saidsef/tika-document-to-text`.

| Component | Source | Image tag | Role |
|---|---|---|---|
| UI | `ui/` | `ui-latest` | Express web app that accepts an upload and forwards it to Tika |
| Server | `function/Dockerfile.server` | `server-latest` | Apache Tika server with Tesseract OCR and a Prometheus JMX exporter |

## Quick start

```shell
kubectl create namespace web
kubectl kustomize deployment/ | kubectl apply -n web -f -
kubectl -n web wait --for=condition=Available deployment --all --timeout=5m
kubectl -n web port-forward svc/tika-ui 8080
```

Open <http://localhost:8080/>, choose a file and select **Convert**.

## Pages

| Page | What it covers |
|---|---|
| [Usage](usage.md) | Web UI, command line and error messages |
| [Deployment](deployment.md) | Manifest layout, ingress overlays, ArgoCD, preview environments and scaling |
| [Configuration](configuration.md) | UI environment variables, the Tika server image and its parser configuration |
| [Operations](operations.md) | Health checks, metrics, logs and troubleshooting |
| [Architecture](architecture.md) | Request flow, OCR, forked parsers and security controls |
| [Development](development.md) | Local setup, tests, documentation, CI and releases |
