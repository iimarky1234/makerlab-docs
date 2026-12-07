# Channels and fields

Use `ThingLarpClient` or a bound `ChannelClient` to create channels, write unlimited numbered fields, query historical telemetry with server-side aggregations, and export CSV files.

## Use unlimited numbered fields

ThingLarp removes the 8-field ceiling from legacy ThingSpeak servers. You can write and read any positive field number (`field1`, `field2`, `field9`, `field15`, `field42`).

Pass field values using keyword arguments, a `fields` dictionary, or both together:

```python
from thinglarp import ThingLarpClient

with ThingLarpClient(write_api_key="YOUR_WRITE_KEY") as client:
    # Keyword arguments
    client.write(field1=22.4, field9=1014.1, field15=0.91)

    # Dictionary keyed by field number or field name
    client.write(fields={1: 22.5, 9: 1014.0, 15: 0.92})

    # Optional status, coordinates, and explicit timestamp
    client.write(
        fields={1: 22.6, 15: 0.93},
        status="calibrated",
        latitude=10.7769,
        longitude=106.7009,
        elevation=12.0,
        created_at="2026-06-01T08:30:00Z",
    )
```

Every `FeedEntry` returned by read methods exposes typed accessors for any field number:

- `entry.field(n)` returns the raw string value for `field{n}`, or `None` if absent.
- `entry.field_float(n)` parses `field{n}` as a `float`, or returns `None`.
- `entry.field_int(n)` parses `field{n}` as an `int`, or returns `None`.

## Work with a scoped `ChannelClient`

When your application operates on one channel repeatedly, call `client.channel(...)` to bind the `channel_id`, `write_api_key`, and `read_api_key` once:

```python
from thinglarp import ThingLarpClient

with ThingLarpClient("thinglarp.iimarky123.io.vn") as client:
    station = client.channel(
        42,
        write_api_key="YOUR_WRITE_KEY",
        read_api_key="YOUR_READ_KEY",
    )

    meta = station.info()
    print(f"Channel: {meta.name} (ID {meta.id})")

    write_res = station.write(field1=26.3, field10=412)
    print("Entry ID:", write_res.entry_id)

    latest = station.read_last_feed(status=True, location=True)
    print("Temperature:", latest.field_float(1))
    print("CO2 ppm (field 10):", latest.field_int(10))
```

`ChannelClient` provides `write`, `bulk_write`, `read_feeds`, `read_last_feed`, `read_field`, `read_last_field`, `read_status`, `export_csv`, `clear_feeds`, and `info`.

## Create, update, list, and delete channels

Channel management methods require a `user_api_key` (either passed to `ThingLarpClient`, set in `THINGLARP_USER_API_KEY`, or supplied per call).

```python
from thinglarp import ThingLarpClient

with ThingLarpClient("thinglarp.iimarky123.io.vn", user_api_key="YOUR_USER_KEY") as client:
    # Create a channel with labels for fields 1, 2, 9, and 15
    ch = client.create_channel(
        name="Rooftop Weather",
        description="High-resolution weather telemetry",
        public_flag=True,
        tags="weather,rooftop,solar",
        metadata='{"panel_watts": 400}',
        field1="Temp C",
        field2="Humidity %",
        field9="Pressure hPa",
        field15="UV Index",
    )
    print("Write key:", ch.write_api_key, "Read key:", ch.read_api_key)

    # Update channel metadata and add field 16
    updated = client.update_channel(
        ch.id,
        description="Updated rooftop weather array",
        field16="Wind Gust m/s",
    )

    # List owned channels and public directory channels
    my_channels = client.list_channels()
    public_weather = client.list_public_channels(tag="weather", page=1)

    # Fetch channel details by ID
    fetched = client.get_channel(ch.id, read_api_key=ch.read_api_key)

    # Clear all feed rows while keeping the channel and its API keys
    client.clear_channel_feeds(ch.id)

    # Permanently delete the channel
    client.delete_channel(ch.id)
```

## Query feeds with filters and aggregations

`read_feeds` and `read_field` support time windows, value bounds, rounding, and rolling window aggregations. Both return a `FeedResponse` containing channel metadata (`response.channel`) and a list of `FeedEntry` objects (`response.feeds`).

| Parameter | Purpose |
| --- | --- |
| `results` | Maximum number of feed entries to return. |
| `days` | Include entries from the last `N` days. |
| `minutes` | Include entries from the last `N` minutes. |
| `start`, `end` | ISO-8601 start and end timestamps for an explicit range. |
| `min_value`, `max_value` | Filter out readings below `min_value` or above `max_value`. |
| `round_digits` | Round numeric field values to a fixed number of decimal places. |
| `timescale` | Return one sample per `N` minutes (or `"daily"`). |
| `average` | Return the arithmetic mean over `N`-minute windows (or `"daily"`). |
| `median` | Return the median over `N`-minute windows (or `"daily"`). |
| `sum_window` | Return the sum over `N`-minute windows (or `"daily"`). |
| `offset`, `timezone` | Shift response timestamps by hour offset or IANA timezone name. |
| `status`, `location`, `metadata` | Set to `True` to include status strings, coordinates, or channel metadata. |

Example querying hourly averages over the past 7 days:

```python
response = client.read_feeds(
    channel_id=42,
    read_api_key="YOUR_READ_KEY",
    days=7,
    average=60,
    round_digits=2,
    min_value=-40,
    max_value=85,
    timezone="Asia/Ho_Chi_Minh",
    status=True,
    location=True,
)

for entry in response.feeds:
    print(entry.created_at, entry.field_float(1), entry.field_float(9))
```

## Read a single field or status log

To reduce payload size when you need one series, use `read_field`, `read_last_field`, or `read_status`:

```python
# Historical values for field 9 only
pressure_series = client.read_field(
    channel_id=42,
    field=9,
    read_api_key="YOUR_READ_KEY",
    results=50,
    round_digits=1,
)

# Latest value for field 9 parsed directly as a float
latest_pressure = client.read_last_field(
    channel_id=42,
    field=9,
    read_api_key="YOUR_READ_KEY",
    as_float=True,
)

# Recent channel status messages
statuses = client.read_status(
    channel_id=42,
    read_api_key="YOUR_READ_KEY",
    days=3,
)
```

## Export feeds as CSV

Download CSV text for an entire channel or a single field with `export_csv`:

```python
from pathlib import Path

csv_text = client.export_csv(
    channel_id=42,
    read_api_key="YOUR_READ_KEY",
    days=30,
    location=True,
    status=True,
)
Path("channel_42.csv").write_text(csv_text, encoding="utf-8")

# Export only field 15
field15_csv = client.export_csv(
    channel_id=42,
    field=15,
    read_api_key="YOUR_READ_KEY",
    results=1000,
)
```

## Module-level convenience functions

For one-off scripts configured through environment variables, call the top-level functions without constructing a client manually:

```python
import thinglarp

thinglarp.write(field1=25.1, field9=1011.8)
feeds = thinglarp.read_feeds(channel_id=42, results=10)
latest_temp = thinglarp.read_last_field(channel_id=42, field=1, as_float=True)
```

If your process sends or reads repeatedly, reuse a `ThingLarpClient` instance so HTTP connections stay pooled.
