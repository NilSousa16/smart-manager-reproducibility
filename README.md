# Smart Manager Reproducibility Package

This repository provides the reproducibility material for the experimental evaluation of the Smart Manager platform.

The experimental environment is documented in:

[`experimental-environment`](experimental-environment)

This directory includes the AWS EC2 configuration, operating system, CPU/RAM information, Java/JVM settings, heap and garbage collector configuration, Apache ServiceMix/Karaf information, thread-pool findings, connector settings, Python simulator dependencies, Prometheus/Grafana versions, JMX Prometheus Exporter configuration, and runtime inspection commands.

## Structure

```text
experimental-environment/
├── evidence/
├── execution/
├── jmx-exporter/
├── jvm/
├── monitoring/
├── paper/
├── servicemix-karaf/
├── simulator/
├── system/
├── manifest.json
└── README.md
