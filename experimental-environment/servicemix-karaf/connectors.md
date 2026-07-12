# Runtime and experimental communication connectors

## Experimental message path

The simulator configuration and source inspection identified HTTP URLs using port 8181 and the `/cxf` context. The simulator code used Python `requests` operations including GET, POST, and PUT against these endpoints.

Representative endpoint patterns:

- `http://<SMART_MANAGER_HOST>:8181/cxf/m2fot/fot-gateway`
- `http://<SMART_MANAGER_HOST>:8181/cxf/m2fot-device/fot-device`
- `http://<SMART_MANAGER_HOST>:8181/cxf/m2fot-status/fot-gateway-status/`
- `http://<SMART_MANAGER_HOST>:8181/cxf/m2fot-device-status/fot-device-status/`

Therefore, the evaluated simulator-to-management-server communication path used HTTP endpoints exposed under `/cxf` on port 8181.

## Pax Web / HTTP

Observed configuration:

    org.osgi.service.http.port = 8181

The running Java process was observed listening on TCP port 8181.

## ActiveMQ / OpenWire

Apache ActiveMQ 5.14.5 bundles were active in the ServiceMix runtime.

Observed transport connector:

    name: openwire
    URI: tcp://0.0.0.0:61616
    maximumConnections: 1000
    wireFormat.maxFrameSize: 104857600 bytes

Additional broker configuration observed:

- Persistence adapter: KahaDB
- Broker memory usage: 70% of JVM heap
- Store usage limit: 100 GB
- Temporary storage limit: 50 GB

The running Java process was observed listening on port 61616.

## Experimental-path distinction

The presence of ActiveMQ/OpenWire in the ServiceMix runtime does not mean that the simulator message path used OpenWire. The inspected simulator configuration and source used HTTP URLs under `/cxf` on port 8181.

## Other observed listening ports

- 9661: JMX Prometheus Exporter HTTP metrics endpoint
- 8101: Karaf remote shell
- 1099 and 44444: JMX/RMI-related runtime ports observed during inspection

## MQTT, AMQP, and CoAP

No matching MQTT, AMQP, or CoAP bundles were returned by the inspected Karaf bundle-list filters.
