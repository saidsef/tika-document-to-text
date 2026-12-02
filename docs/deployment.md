# Deployment

## Prerequisites

- A Kubernetes cluster, version 1.27 or later
- `kubectl`, which builds the manifests with its built-in Kustomize
- An NGINX Ingress controller or a Gateway API implementation, to publish the UI outside the cluster (optional)
- [ArgoCD](https://argo-cd.readthedocs.io/), to deploy from Git (optional)

## Manifest layout

| Path | Contents |
|---|---|
| `deployment/` | Entry point. Adds common labels and annotations to the base. |
| `deployment/k8s/base/ui/` | UI Deployment, Service, HorizontalPodAutoscaler and NetworkPolicy |
| `deployment/k8s/base/server/` | Tika Deployment, Service and HorizontalPodAutoscaler |
| `deployment/k8s/nginx-ingress/` | Base plus an NGINX Ingress for the UI |
| `deployment/k8s/gateway-api/` | Base plus a Gateway API HTTPRoute for the UI |
| `deployment/preview/` | NGINX overlay that runs the images built for a pull request |
| `deployment/argocd/` | ArgoCD Application |

The manifests do not set a namespace. Pass `-n` to `kubectl apply`, or set `namespace` in a Kustomize overlay of your own.

## Base install

```shell
kubectl create namespace web
kubectl kustomize deployment/ | kubectl apply -n web -f -
kubectl -n web wait --for=condition=Available deployment --all --timeout=5m
kubectl -n web port-forward svc/tika-ui 8080
```

The base creates ClusterIP Services only. The port-forward makes the UI reachable at <http://localhost:8080/>.

## NGINX Ingress

Set `host` in `deployment/k8s/nginx-ingress/ingress.yml` to your hostname, then apply the overlay:

```shell
kubectl kustomize deployment/k8s/nginx-ingress/ | kubectl apply -n web -f -
```

The Ingress removes the NGINX limit on request bodies, because the UI enforces its own upload limit. It also raises the proxy read and send timeouts for long OCR jobs.

## Gateway API

Point `parentRefs` in `deployment/k8s/gateway-api/route.yml` at your own Gateway and listener, then apply the overlay:

```shell
kubectl kustomize deployment/k8s/gateway-api/ | kubectl apply -n web -f -
```

The HTTPRoute raises its request and backend timeouts for the same reason as the Ingress.

Both overlays build on `deployment/k8s/base/` directly. They leave out the labels and annotations that `deployment/kustomization.yml` adds. Keep their timeouts above `TIKA_TIMEOUT_MS`, as [Configuration](configuration.md#limits-and-timeouts) explains.

## ArgoCD

```shell
kubectl apply -f deployment/argocd/application.yml
```

The Application syncs `deployment/` into the `web` namespace, which it creates. It prunes resources that leave the repository, and deploys the revision that `targetRevision` names. Set that field to the release tag or branch to deploy before applying the file. Release tags follow the pattern `vYYYY.MM`, as [Development](development.md#ci-and-releases) describes.

## Preview environments

CI pushes the images built for a pull request with the tags `server-merge` and `ui-merge`. `deployment/preview/` runs those images behind the NGINX overlay on a preview hostname. Every pull request pushes to the same two tags. A preview shows the pull request that CI built most recently.

CI adds the `preview` label to a pull request once its tests, image build and kind deployment succeed.

## Image tags

Both Deployments name their image in full and pull it on every start. To run another build, change `image` in each Deployment, as `deployment/preview/kustomization.yml` does with a JSON patch. The two components share one image repository and differ only by tag. A Kustomize `images` entry for that repository would set both Deployments to the same tag.

## Resources and scaling

Each component starts with one replica. A HorizontalPodAutoscaler adds replicas when CPU or memory utilisation rises. The Deployment manifests set the requests and limits.

The Tika container runs several JVMs: the server itself and the forked parser JVMs that `pipes.numClients` sets. Server and fork heaps must fit inside the container memory limit together. The `ENTRYPOINT` of `function/Dockerfile.server` sets the server heap, and `pipes.forkedJvmArgs` sets each fork heap. Raise the memory limit before raising `numClients` or either heap.

Both Services use client IP session affinity. Each UI pod sends its conversions to one Tika pod while it stays busy. Extra Tika replicas take load only when several UI pods run.

The root filesystem of each container is read-only. Tika writes its temporary files to `/tmp`, which is an `emptyDir` volume with a size limit.
