# MQTT streaming

`ThingLarpMQTT` connects to ThingLarp's embedded MQTT broker to publish multi-field or single-field telemetry and receive live channel updates via callbacks.

## Install the MQTT extra

Before using `ThingLarpMQTT`, install the optional `[mqtt]` dependency:

```bash
pip install "thinglarp[mqtt]"
```

If the dependency is missing, instantiating `ThingLarpMQTT` raises `MqttDependencyError`.

## Broker transports and ThingLarp Traefik ports

ThingLarp behind Traefik (for example `mqtt.iimarky123.io.vn`) exposes four MQTT entrypoints. Choose the combination of `transport`, `use_tls`, `port`, and `ws_path` that matches your network environment:

| Mode | `transport` | `use_tls` | Default port | `ws_path` | When to use |
| --- | --- | --- | --- | --- | --- |
| Plain TCP | `"tcp"` | `False` | `1883` | Ignored | Local LAN or trusted private network. |
| MQTTS (TLS) | `"tcp"` | `True` | `8883` | Ignored | Production IoT devices over the public internet. |
| Plain WebSockets | `"websockets"` | `False` | `8083` | `"/mqtt"` | Local testing over WebSockets without TLS. |
| Secure WebSockets (WSS) | `"websockets"` | `True` | `443` | `"/mqtt"` | Networks or corporate firewalls that only allow outbound HTTPS port 443. |

When `port=None` (the default), `ThingLarpMQTT` picks the standard port for the selected transport and TLS flag (`1883`, `8883`, `8083`, or `443`).

=== "MQTTS TLS (:8883)"

    ```python
    from thinglarp import ThingLarpMQTT

    mqtt = ThingLarpMQTT(
        host="mqtt.iimarky123.io.vn",
        client_id="DEVICE_CLIENT_ID",
        username="DEVICE_USERNAME",
        password="DEVICE_PASSWORD",
        use_tls=True,
    )
    ```

=== "WSS (:443 /mqtt)"

    ```python
    from thinglarp import ThingLarpMQTT

    mqtt = ThingLarpMQTT(
        host="mqtt.iimarky123.io.vn",
        client_id="DEVICE_CLIENT_ID",
        username="DEVICE_USERNAME",
        password="DEVICE_PASSWORD",
        transport="websockets",
        use_tls=True,
        ws_path="/mqtt",
    )
    ```

=== "Plain TCP (:1883)"

    ```python
    from thinglarp import ThingLarpMQTT

    mqtt = ThingLarpMQTT(
        host="localhost",
        client_id="DEVICE_CLIENT_ID",
        username="DEVICE_USERNAME",
        password="DEVICE_PASSWORD",
        port=1883,
    )
    ```

=== "Plain WS (:8083 /mqtt)"

    ```python
    from thinglarp import ThingLarpMQTT

    mqtt = ThingLarpMQTT(
        host="mqtt.iimarky123.io.vn",
        client_id="DEVICE_CLIENT_ID",
        username="DEVICE_USERNAME",
        password="DEVICE_PASSWORD",
        transport="websockets",
        use_tls=False,
        port=8083,
        ws_path="/mqtt",
    )
    ```

!!! warning "Self-signed development certificates"
    Pass `tls_insecure=True` only when testing against a local broker with a self-signed certificate. Keep `tls_insecure=False` (the default) in production so TLS certificates are verified.

## Publish multi-field and single-field updates

Use `publish` to send multiple fields (including unlimited fields above `field8`) along with optional status, coordinates, or timestamps. Use `publish_field` for compact single-value updates.

```python
from thinglarp import ThingLarpMQTT

mqtt = ThingLarpMQTT(
    host="mqtt.iimarky123.io.vn",
    client_id="DEVICE_CLIENT_ID",
    username="DEVICE_USERNAME",
    password="DEVICE_PASSWORD",
    use_tls=True,
    keepalive=60,
)

mqtt.connect()
mqtt.loop_start()

# Publish multiple fields plus status and coordinates
mqtt.publish(
    channel_id=42,
    field1=25.4,
    field9=1013.2,
    field15=0.78,
    status="active",
    latitude=10.7769,
    longitude=106.7009,
    elevation=10.0,
    qos=1,
)

# Publish using a fields dict
mqtt.publish(channel_id=42, fields={1: 25.5, 15: 0.79})

# Publish a single field value
mqtt.publish_field(channel_id=42, field=9, value=1013.4, qos=0)

mqtt.loop_stop()
mqtt.disconnect()
```

## Subscribe to live channel updates

Register callbacks for full channel updates or for a specific field number using `subscribe`.

- Call `loop_start()` and `loop_stop()` to process MQTT packets on a background thread alongside your application code.
- Call `loop_forever()` when your process acts as a dedicated subscriber daemon.

```python
from thinglarp import ThingLarpMQTT

def handle_channel_update(topic: str, payload: str) -> None:
    print(f"[channel] {topic} -> {payload}")

def handle_field9(topic: str, payload: str) -> None:
    print(f"[field9] {topic} -> {payload}")

mqtt = ThingLarpMQTT(
    host="mqtt.iimarky123.io.vn",
    client_id="SUBSCRIBER_CLIENT_ID",
    username="SUBSCRIBER_USERNAME",
    password="SUBSCRIBER_PASSWORD",
    transport="websockets",
    use_tls=True,
    ws_path="/mqtt",
)

mqtt.connect()
mqtt.subscribe(channel_id=42, callback=handle_channel_update, qos=0)
mqtt.subscribe(channel_id=42, callback=handle_field9, field=9, qos=0)

try:
    mqtt.loop_forever()
except KeyboardInterrupt:
    mqtt.disconnect()
```
