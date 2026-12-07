# Quickstart

In this tutorial, you connect to a ThingLarp server, create a channel with unlimited fields, write telemetry, read the stored values back, and subscribe to live updates over MQTT.

## Prerequisites

Before you start, complete these requirements:

- Install `thinglarp` with MQTT support using `pip install "thinglarp[mqtt]"`. See [Installation](installation.md) for other options.
- Have a running ThingLarp server, such as `http://localhost:3000` or `thinglarp.iimarky123.io.vn`.
- Copy your User API key from your ThingLarp account profile.

## 1. Connect to your server

Create a `ThingLarpClient` and call `health()` to confirm that the server responds.

```python
from thinglarp import ThingLarpClient

client = ThingLarpClient(
    "thinglarp.iimarky123.io.vn",
    user_api_key="YOUR_USER_API_KEY",
)

print(client.health())
```

You should see a health status payload from the server without an exception.

## 2. Create a channel with unlimited fields

Create a channel that defines fields beyond the legacy 8-field limit. Pass field labels as keyword arguments (`field1`, `field2`, `field9`, `field12`) or in a `fields` dictionary.

```python
channel = client.create_channel(
    name="Greenhouse Array",
    description="Soil, climate, and irradiance telemetry",
    field1="Temperature C",
    field2="Humidity %",
    field9="Barometric Pressure hPa",
    field12="Solar Irradiance W/m2",
)

print("Channel ID:", channel.id)
print("Write API key:", channel.write_api_key)
print("Read API key:", channel.read_api_key)
```

You should see the new numeric `channel.id` together with its generated `write_api_key` and `read_api_key`.

## 3. Send readings to the channel

Bind a scoped `ChannelClient` with `client.channel(...)` so you do not repeat the channel ID or keys on every call, then write a reading.

```python
ch = client.channel(
    channel.id,
    write_api_key=channel.write_api_key,
    read_api_key=channel.read_api_key,
)

result = ch.write(
    field1=23.8,
    field2=61.4,
    field9=1012.7,
    field12=485.0,
    status="Sensor array online",
)

print("Created entry ID:", result.entry_id)
```

You should see `Created entry ID: 1`.

## 4. Read the latest feed and single field

Read the most recent `FeedEntry` and extract typed values with `.field_float(n)`. You can also fetch a single field directly with `read_last_field`.

```python
latest = ch.read_last_feed(status=True)
print("Timestamp:", latest.created_at)
print("Temperature:", latest.field_float(1))
print("Pressure (field 9):", latest.field_float(9))
print("Irradiance (field 12):", latest.field_float(12))
print("Status:", latest.status)

pressure = ch.read_last_field(9, as_float=True)
print("Direct field 9 read:", pressure)

client.close()
```

You should see `23.8`, `1012.7`, `485.0`, `"Sensor array online"`, and `1012.7` printed to stdout.

!!! tip "One-line scripts"
    For quick cron jobs or shell scripts that rely on environment variables (`THINGLARP_URL`, `THINGLARP_WRITE_API_KEY`, `THINGLARP_READ_API_KEY`), you can call `thinglarp.write(field1=23.8, field9=1012.7)`, `thinglarp.read_feeds(channel_id=1)`, and `thinglarp.read_last_field(channel_id=1, field=9, as_float=True)` directly.

## 5. Subscribe and publish over MQTT

Create an MQTT device in the ThingLarp web UI, authorize it for your channel, and copy its `client_id`, `username`, and `password`. Then subscribe to live updates and publish a message.

```python
import time
from thinglarp import ThingLarpMQTT

def on_reading(topic: str, payload: str) -> None:
    print(f"Received on {topic}: {payload}")

mqtt = ThingLarpMQTT(
    host="mqtt.iimarky123.io.vn",
    client_id="YOUR_MQTT_CLIENT_ID",
    username="YOUR_MQTT_USERNAME",
    password="YOUR_MQTT_PASSWORD",
    use_tls=True,
)

mqtt.connect()
mqtt.loop_start()
mqtt.subscribe(channel.id, on_reading)

mqtt.publish(channel.id, field1=24.1, field9=1012.9, status="mqtt update")
time.sleep(2)

mqtt.loop_stop()
mqtt.disconnect()
```

You should see `on_reading` print the subscribed topic and the published payload within a second.

## Next steps

- Learn filtering, time windows, aggregations, and CSV export in [Channels and fields](../guides/channels-and-fields.md).
- Batch historical telemetry and run concurrent async workloads in [Bulk writes and async](../guides/bulk-and-async.md).
- Configure TCP, MQTTS, WS, and WSS broker connections in [MQTT streaming](../guides/mqtt.md).
