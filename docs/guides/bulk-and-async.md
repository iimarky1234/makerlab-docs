# Bulk writes and async

Use `bulk_write` to upload buffered sensor readings in a single HTTP request, and use `AsyncThingLarpClient` to run many channel reads or writes concurrently with `asyncio`.

## Bulk write buffered telemetry

Battery-powered nodes and edge gateways often collect samples offline and flush them in batches. `bulk_write` accepts a list of update dictionaries and returns a `BulkWriteResult`.

### Absolute timestamps

Use `time_format="absolute"` (the default) when every sample has an ISO-8601 `created_at` timestamp:

```python
from thinglarp import ThingLarpClient

updates = [
    {
        "created_at": "2026-06-01T10:00:00Z",
        "field1": 24.1,
        "field9": 1012.4,
        "status": "batch-1",
    },
    {
        "created_at": "2026-06-01T10:05:00Z",
        "field1": 24.3,
        "field9": 1012.2,
    },
    {
        "created_at": "2026-06-01T10:10:00Z",
        "field1": 24.5,
        "field9": 1012.0,
    },
]

with ThingLarpClient("thinglarp.iimarky123.io.vn", write_api_key="YOUR_WRITE_KEY") as client:
    result = client.bulk_write(channel_id=42, updates=updates, time_format="absolute")
    print("Bulk write result:", result)
```

### Relative `delta_t` offsets

Use `time_format="relative"` when the device tracks elapsed seconds since the previous sample instead of wall-clock time. Each dictionary provides an integer `delta_t` in seconds:

```python
relative_updates = [
    {"delta_t": 0, "field1": 18.2, "field12": 120.5},
    {"delta_t": 15, "field1": 18.4, "field12": 122.0},
    {"delta_t": 15, "field1": 18.5, "field12": 125.8},
]

with ThingLarpClient("thinglarp.iimarky123.io.vn") as client:
    ch = client.channel(42, write_api_key="YOUR_WRITE_KEY")
    result = ch.bulk_write(relative_updates, time_format="relative")
    print("Bulk write result:", result)
```

## Concurrent workloads with `AsyncThingLarpClient`

`AsyncThingLarpClient` mirrors `ThingLarpClient` with `async` methods, plus `AsyncChannelClient` and `AsyncTalkBackClient` scoped helpers. Always open it with `async with` so the underlying HTTP connection pool closes cleanly.

### Poll multiple channels concurrently

Fetch the latest reading from dozens of channels in parallel using `asyncio.gather`:

```python
import asyncio
from thinglarp import AsyncThingLarpClient

CHANNELS = [
    (1, "READ_KEY_1"),
    (2, "READ_KEY_2"),
    (3, "READ_KEY_3"),
]

async def poll_all() -> None:
    async with AsyncThingLarpClient("thinglarp.iimarky123.io.vn") as client:
        tasks = [
            client.read_last_feed(channel_id=cid, read_api_key=key)
            for cid, key in CHANNELS
        ]
        entries = await asyncio.gather(*tasks)

        for (cid, _), entry in zip(CHANNELS, entries):
            print(f"Channel {cid}: field1={entry.field_float(1)} at {entry.created_at}")

asyncio.run(poll_all())
```

### Ingest telemetry from multiple devices concurrently

Bind an `AsyncChannelClient` per device and upload readings in parallel:

```python
import asyncio
from thinglarp import AsyncThingLarpClient

async def push_fleet_batch() -> None:
    async with AsyncThingLarpClient("thinglarp.iimarky123.io.vn") as client:
        north = client.channel(10, write_api_key="NORTH_WRITE_KEY")
        south = client.channel(11, write_api_key="SOUTH_WRITE_KEY")

        res_north, res_south = await asyncio.gather(
            north.write(field1=21.4, field9=1013.1),
            south.write(field1=23.9, field9=1011.6),
        )
        print("North entry:", res_north.entry_id)
        print("South entry:", res_south.entry_id)

asyncio.run(push_fleet_batch())
```

!!! tip "Rate limiting and concurrency bounds"
    When polling or writing across hundreds of channels, wrap calls with `asyncio.Semaphore(20)` to cap in-flight sockets and keep server latency predictable.
