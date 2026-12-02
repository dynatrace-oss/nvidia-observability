# DCGM Exporter: OpenTelemetry Collector

An OpenTelemetry Collector scrapes the exporter endpoint and sends metrics to the [Dynatrace OTLP API](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api). See also [Prometheus via the Collector](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector/use-cases/prometheus).

## 1. Create an API token

Access Tokens page, scope `metrics.ingest`.

## 2. Collector config

Copy [otelcol-config.yaml](otelcol-config.yaml). It scrapes the exporter and exports metrics only.

## 3. Run the collector

The Docker container must be able to reach the exporter host.

```
export DCGM_HOST=<exporter host IP>
export DCGM_PORT=9400
export DT_BASE_URL=https://<your-env>.live.dynatrace.com
export DT_API_TOKEN=<your token>

docker run \
    -e DCGM_TARGET=dcgm-host:$DCGM_PORT \
    -e DT_BASE_URL=$DT_BASE_URL \
    -e DT_API_TOKEN=$DT_API_TOKEN \
    -v "${PWD}/otelcol-config.yaml":/etc/otelcol/config.yaml \
    --add-host "dcgm-host:$DCGM_HOST" \
    otel/opentelemetry-collector-contrib --config /etc/otelcol/config.yaml
```

## Validate

Metric names start with `DCGM`. See the [dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter) repo for the list.

```
timeseries avg(DCGM_FI_DEV_GPU_UTIL)
```
