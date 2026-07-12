# Smart Manager Experimental Environment

This directory documents the hardware, runtime, communication, simulator, and monitoring configuration used in the Smart Manager experimental environment.

## Environment summary

| Component | Configuration |
|---|---|
| Cloud | Amazon Web Services (AWS) EC2 |
| Instance type | `t3.large` |
| Operating system | Debian GNU/Linux 12 (bookworm) |
| Architecture | x86_64 |
| vCPUs | 2 |
| CPU exposed to guest OS | Intel(R) Xeon(R) Platinum 8175M CPU @ 2.50 GHz |
| Memory visible to guest OS | 7.7 GiB |
| Swap | Disabled |
| Java distribution | Eclipse Temurin OpenJDK |
| Java version | 1.8.0_372-b07 (OpenJDK 8u372) |
| JVM | OpenJDK 64-Bit Server VM, server mode |
| Initial heap | 128 MiB (`-Xms128M`) |
| Maximum heap | 512 MiB (`-Xmx512M`) |
| Effective garbage collector | Parallel GC (`-XX:+UseParallelGC`) |
| Apache ServiceMix | 7.0.1 |
| Apache Karaf | 4.0.9 |
| JMX Prometheus Exporter | 0.20.0 |
| JMX Exporter port | 9661 |
| Experimental message path | HTTP endpoints under `/cxf` on port 8181 |
| Python runtime | Python 3.10.12 |
| pip | 22.0.2 |
| Prometheus | 2.54.1, Docker image `prom/prometheus:v2.54.1` |
| Grafana | Grafana OSS 10.4.2, Docker image `grafana/grafana-oss:10.4.2` |

## Directory structure

- `system/`: cloud VM, OS, CPU, RAM, and swap.
- `jvm/`: Java/JVM options, heap, and garbage collector.
- `servicemix-karaf/`: runtime, thread-pool findings, and connectors.
- `jmx-exporter/`: JMX Prometheus Exporter version and rules.
- `simulator/`: Python runtime evidence and HTTP communication path.
- `monitoring/`: Prometheus/Grafana versions, Docker image digests, and scrape configuration.
- `execution/`: startup and inspection commands.
- `paper/`: manuscript paragraph and reviewer-response draft.
- `evidence/`: inspection logs available when the package was assembled.

## Reproducibility caveats

1. No explicit thread-pool sizing was found in the inspected ServiceMix/Karaf configuration files or Jetty XML.
2. The inspected Pax Web configuration contained legacy absolute paths from a previous environment; these are documented as evidence, not as a recommended portable configuration.
3. ActiveMQ/OpenWire was active in ServiceMix, but the simulator path inspected for the experiments used HTTP endpoints on port 8181 under `/cxf`.
4. The simulator dependency list is included in `simulator/requirements-experiment.txt`, generated from `pip freeze | sort` in the experiment virtual environment.

For publication, place this directory in a versioned GitHub tag or release and cite the immutable release URL.
