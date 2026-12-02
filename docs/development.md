# Development

## Prerequisites

- Node.js, at the version that `engines` in `ui/package.json` requires
- Docker, to run a Tika server
- [uv](https://docs.astral.sh/uv/), to build this documentation

## UI

```shell
cd ui
npm install
npm test
HOST=127.0.0.1 HOST_PORT=9998 npm start
```

The UI listens on <http://localhost:8080/>.

`npm start` and `npm test` first run `npm run build`. The build compiles `styles/app.css` with Tailwind CSS and copies the Preline dropdown script into `public/build/`, which Git ignores. Run `npm run build` again after editing the stylesheet, or the class names in `views/` or `public/js/`.

## Tika server

The upstream image runs Tika with the parser configuration from this repository:

```shell
docker run --rm -p 9998:9998 \
  -v "$PWD/function/tika-config.json:/tika-config.json:ro" \
  "$(awk '/^FROM/ {print $2}' function/Dockerfile.server)" -c /tika-config.json
```

The `awk` command reads the base image from `function/Dockerfile.server`. The local server then runs the Tika release that CI builds on. The upstream image lacks the extra Tesseract languages, image codecs, parser packages and metrics agent that the project image adds. To test those, build and run the project image instead:

```shell
docker build -t tika-server -f function/Dockerfile.server function
docker run --rm -p 8070:8070 -p 7072:7072 -e POD_IP=0.0.0.0 tika-server
```

Start the UI against it with `HOST=127.0.0.1 npm start`, because `HOST_PORT` defaults to `8070`.

## Tests

`npm test` runs the Node.js test runner on `ui/test/`. The tests start the UI against a stub Tika server. They cover the Content Security Policy, upload limits, mapping of Tika errors to messages, HTML escaping and the handling of a forged `Host` header.

## Dev container

`.devcontainer/devcontainer.json` opens the repository in a Node.js container, forwards port 8080 and installs the UI dependencies.

## Documentation

Read the Docs builds this site from `mkdocs.yml` and `.readthedocs.yaml`. It installs the `docs` dependency group from `uv.lock`. MkDocs runs in strict mode, and a broken link fails the build. To preview the site locally:

```shell
uv run --only-group docs mkdocs serve
```

Pages live in `docs/`, and each new page needs an entry in `nav` in `mkdocs.yml`. Link to a file outside `docs/` by its GitHub URL, because strict mode rejects a relative link that leaves the documentation directory.

## CI and releases

| Workflow | Trigger | Jobs |
|---|---|---|
| CI (`docker.yml`) | Pushes to `main`, and pull requests that touch `function/`, `ui/`, `deployment/` or the workflow | Runs the UI tests, builds both images for `linux/amd64` and `linux/arm64`, pushes them to GHCR and scans them with Trivy. On pull requests it also reviews new dependencies and applies the manifests to a kind cluster. |
| Tagging (`tagging.yml`) | CI finishing on `main` | Points the current month's `vYYYY.MM` tag at the head of `main`, and creates that tag if it does not exist yet. |
| Release (`release.yml`) | Tagging finishing on `main` | Creates a GitHub release for the current month's tag if it does not exist yet. |
| Issues (`issues.yml`) | A new issue | Posts a thank-you comment on the issue. |

CI tags each image with its component and the last segment of the Git ref:

| Build | Image tags |
|---|---|
| Push to `main` | `server-latest`, `ui-latest` |
| Pull request | `server-merge`, `ui-merge` |
| Manual run on another branch | `server-<branch>`, `ui-<branch>` |

Dependabot proposes weekly updates for GitHub Actions, Docker base images, npm packages in `ui/` and Python packages for the documentation. It skips major releases of Apache Tika.
