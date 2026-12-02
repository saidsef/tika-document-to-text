# Operations

## Health checks

| Component | Check | Target |
|---|---|---|
| UI | Readiness probe and image `HEALTHCHECK` | `GET /healthz` on port 8080, which returns `{"status":"healthy"}` |
| UI | Liveness probe | TCP connection to port 8080 |
| Server | Startup probe, readiness probe and image `HEALTHCHECK` | `GET /version` on port 8070 |
| Server | Liveness probe | TCP connection to port 8070 |

`/healthz` reports on the UI process only and does not call Tika. The UI stays ready while Tika is down, and conversions fail until Tika recovers.

## Metrics

| Component | Endpoint | Contents |
|---|---|---|
| UI | `GET /metrics` on port 8080 | Default Node.js process metrics from `prom-client`, such as CPU, memory, event loop lag and garbage collection |
| Server | `GET /metrics` on port 7072 | Every JMX MBean that the Prometheus JMX exporter finds, with lower-case metric and label names |

Both pod templates carry `prometheus.io/scrape` and `prometheus.io/port` annotations for annotation-based discovery. The `tika-server` Service also exposes the exporter as its `metrics` port. The UI does not export request or conversion counters.

## Logs

The UI logs each failed request to standard error with its status, method, URL and error message. It does not log successful requests.

The Tika server JVM writes its garbage collection log to standard output.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Every conversion fails with `500`, and the UI log shows `ENOTFOUND` or `ECONNREFUSED` | The UI cannot reach Tika. | Check `HOST` and `HOST_PORT`, the `tika-server` endpoints, and DNS egress in the UI NetworkPolicy. |
| `429` responses | Every forked parser is busy. | Retry after the `Retry-After` delay, or add capacity as [Deployment](deployment.md#resources-and-scaling) describes. |
| `502` with "ran out of time or memory" | A forked parser hit its heap or a time limit. | Raise the fork heap in `pipes.forkedJvmArgs` together with the container memory limit, or raise `totalTaskTimeoutMillis`. |
| `504` | Tika stayed silent for longer than `TIKA_TIMEOUT_MS`. | Nest the timeouts as [Configuration](configuration.md#limits-and-timeouts) describes. |
| Tika pod restarts with `OOMKilled` | Server and fork heaps together exceed the container memory limit. | Lower a heap or `pipes.numClients`, or raise the limit. |
