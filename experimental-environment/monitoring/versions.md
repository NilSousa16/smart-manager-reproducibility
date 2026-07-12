# Monitoring software versions and configuration

## Prometheus

Version: 2.54.1
Docker image: `prom/prometheus:v2.54.1`
Docker image digest:
`prom/prometheus@sha256:f6639335d34a77d9d9db382b92eeb7fc00934be8eae81dbc03b31cfe90411a94`

Build information:
- revision: `e6cfa720fbe6280153fab13090a483dbd40bece3`
- build date: `20240827-10:56:41`
- Go version: `go1.22.6`
- platform: `linux/amd64`

Configuration file mounted from host:
`/home/labes2/repositories/wiser/experiments/prometheus.yml -> /etc/prometheus/prometheus.yml`

Effective scrape settings:
- global scrape interval: 5 s
- `m2server`: scrape interval 15 s; timeout 12 s; path `/metrics`; target `<SMART_MANAGER_HOST>:9661`
- `sim_local`: scrape interval 15 s; timeout 10 s; targets `host.docker.internal:9667` and `host.docker.internal:9668`

## Grafana

Version: Grafana OSS 10.4.2
Docker image: `grafana/grafana-oss:10.4.2`
Docker image digest:
`grafana/grafana-oss@sha256:7d5faae481a4c6f436c99e98af11534f7fd5e8d3e35213552dd1dd02bc393d2e`

Build information:
- commit: `701c851be7a930e04fbc6ebb1cd4254da80edd4c`
- branch: `v10.4.x`

## JMX Prometheus Exporter

Version: 0.20.0
Deployment mode: Java agent
Metrics port: 9661
