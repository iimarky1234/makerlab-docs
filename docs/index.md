# ThingLarp Python SDK

`thinglarp` is a typed Python client for the ThingLarp IoT platform. It supports synchronous HTTP, asynchronous HTTP with `asyncio`, and real-time MQTT over TCP, TLS, WebSockets, and WSS.

Unlike legacy ThingSpeak deployments limited to 8 fields per channel, ThingLarp channels support unlimited numbered fields (`field1`, `field2`, `field9`, `field15`, and beyond). Every method in `thinglarp` accepts arbitrary field numbers through either a `fields` dictionary or keyword arguments.

## Quick example

Install the package with `pip install thinglarp`, then write and read unlimited fields in a few lines:

```python
from thinglarp import ThingLarpClient

with ThingLarpClient("thinglarp.iimarky123.io.vn", write_api_key="YOUR_WRITE_KEY") as client:
    result = client.write(field1=24.6, field9=1013.2, field15=0.84, status="nominal")
    print(f"Stored entry {result.entry_id}")

    latest = client.read_last_feed(channel_id=1, read_api_key="YOUR_READ_KEY")
    print(latest.field_float(1), latest.field_float(9), latest.field_float(15))
```

Bare domain names such as `thinglarp.iimarky123.io.vn` resolve to `https://` automatically. Local URLs such as `http://localhost:3000` keep their explicit scheme.

## Capabilities

<div class="grid cards" markdown>

-   **Unlimited channel fields**

    ---

    Write, filter, aggregate, and export any numbered field (`field1` through `fieldN`) with typed `FeedEntry` helpers.

    [Channels and fields guide](guides/channels-and-fields.md)

-   **Bulk ingestion and async I/O**

    ---

    Send batches with absolute timestamps or relative `delta_t` offsets, and poll many devices concurrently with `AsyncThingLarpClient`.

    [Bulk writes and async guide](guides/bulk-and-async.md)

-   **MQTT over TCP, TLS, WS, and WSS**

    ---

    Publish telemetry and subscribe to live channel updates across all four ThingLarp Traefik broker endpoints.

    [MQTT streaming guide](guides/mqtt.md)

-   **TalkBack, Alerts, and ThingHTTP**

    ---

    Queue device commands in FIFO order, dispatch email alerts, trigger ThingHTTP actions, and inspect account usage.

    [Apps and automation guide](guides/apps-and-automation.md)

</div>

## Next steps

- Install the library and configure API key environment variables in [Installation](getting-started/installation.md).
- Build a working channel, publish readings, and listen over MQTT in the [Quickstart](getting-started/quickstart.md).
- Handle HTTP errors, timeouts, and network dropouts in [Error handling](guides/error-handling.md).
- Browse every class, method, model, and exception in the [API reference](reference/api.md).
