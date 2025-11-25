
# 📘  Observability & Telemetry

The API Gateway ships with a full observability stack.

Metrics

Exposed at:

/metrics

Includes:

HTTP latency & RPS

Worker throughput

KMS signing duration

Queue depth

Error counts


## Dashboards

Grafana dashboards included for:

Gateway summary

Worker internals

Transaction flow


Trace Support

OpenTelemetry exports:

Request spans

Worker events

Signing latency

RPC performance traces


### OTEL exporters support:

Tempo

Jaeger

Honeycomb

