# Startup and runtime inspection commands

## Smart Manager / ServiceMix / Karaf

Observed startup command:

    ./servicemix

Observed Java main class:

    org.apache.karaf.main.Main

## JMX Prometheus Exporter

Observed JVM Java-agent option:

    -javaagent:/opt/jmx_prometheus_javaagent.jar=9661:/opt/jmx_exporter_config.yml

## Monitoring containers

Observed Docker images:

    prom/prometheus:v2.54.1
    grafana/grafana-oss:10.4.2

## Runtime inspection commands

System:
    cat /etc/os-release
    lscpu
    nproc
    free -h

EC2 metadata:
    TOKEN=$(curl -sS -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
    curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-type

Java/JVM:
    java -version
    pgrep -af java
    jcmd <PID> VM.command_line
    jcmd <PID> VM.flags
    jcmd <PID> GC.heap_info
    jinfo -flag UseParallelGC <PID>
    jinfo -flag UseG1GC <PID>
    jinfo -flag UseConcMarkSweepGC <PID>
    jinfo -flag UseSerialGC <PID>

JMX Exporter:
    jar tf /opt/jmx_prometheus_javaagent.jar
    jar xf /opt/jmx_prometheus_javaagent.jar META-INF/MANIFEST.MF
    cat META-INF/MANIFEST.MF
    sha256sum /opt/jmx_prometheus_javaagent.jar
    cat /opt/jmx_exporter_config.yml

ServiceMix/Karaf:
    grep -RniE 'maxThreads|minThreads|threadPool|thread.pool|executor|queueSize|poolSize|maxPoolSize' etc/ 2>/dev/null
    grep -RniE 'jetty|pax.web|cxf|http.port|https.port|connector' etc/ 2>/dev/null
    ss -ltnp | grep java

Prometheus and Grafana:
    docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
    docker exec prometheus prometheus --version
    docker inspect prometheus --format '{{.Config.Image}}'
    docker image inspect $(docker inspect prometheus --format '{{.Image}}') --format '{{index .RepoDigests 0}}'
    docker exec grafana grafana server -v
    docker inspect grafana --format '{{.Config.Image}}'
    docker image inspect $(docker inspect grafana --format '{{.Image}}') --format '{{index .RepoDigests 0}}'
    docker inspect prometheus --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
    docker exec prometheus cat /etc/prometheus/prometheus.yml

Python simulator:
    cd /home/labes2/repositories/wiser/m2smartsimulation/backend
    source venv/bin/activate
    python --version
    python -VV
    which python
    python -m pip --version
    pip freeze | sort > requirements-experiment.txt
