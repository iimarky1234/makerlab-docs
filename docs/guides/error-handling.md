# Error handling

All SDK errors inherit from `ThingLarpError`. Catch specific subclasses to separate permanent configuration faults (such as invalid API keys) from transient network or server errors that should be retried.

## Exception hierarchy

| Exception | Parent | Cause |
| --- | --- | --- |
| `ThingLarpError` | `Exception` | Base class for every exception raised by `thinglarp`. |
| `AuthenticationError` | `ThingLarpError` | HTTP `401` or `403`. Missing, expired, or unauthorized API key or session cookie. |
| `NotFoundError` | `ThingLarpError` | HTTP `404`. Channel, field, TalkBack queue, or command ID does not exist. |
| `ValidationError` | `ThingLarpError` | HTTP `400` or `422`, or invalid client-side arguments such as missing required keys. |
| `ServerError` | `ThingLarpError` | HTTP `5xx`. Upstream server failure or temporary overload. |
| `TransportError` | `ThingLarpError` | Connection timeout, DNS failure, TLS handshake error, or dropped socket before a valid HTTP response. |
| `MqttDependencyError` | `ThingLarpError` | `ThingLarpMQTT` was used without installing the `[mqtt]` extra (`pip install "thinglarp[mqtt]"`). |

## Configure timeouts and TLS verification

Set `timeout` (in seconds, default `15.0`) and `verify` (default `True`) on `ThingLarpClient` or `AsyncThingLarpClient`:

```python
from thinglarp import ThingLarpClient

# Custom timeout and private CA bundle
client = ThingLarpClient(
    "thinglarp.iimarky123.io.vn",
    write_api_key="YOUR_WRITE_KEY",
    timeout=5.0,
    verify="/etc/ssl/certs/company-ca.pem",
)
```

!!! warning "TLS verification"
    Pass `verify=False` only against a local test server with a self-signed certificate. Keep `verify=True` (or provide a CA bundle path) in production.

## Resilient IoT sensor loop pattern

Long-running field devices should retry `TransportError` and `ServerError` with bounded exponential backoff, while failing fast or logging alerts on `AuthenticationError` and `ValidationError`:

```python
import logging
import time
from thinglarp import (
    AuthenticationError,
    ServerError,
    ThingLarpClient,
    TransportError,
    ValidationError,
)

logger = logging.getLogger("sensor-node")

def read_sensor() -> dict[int, float]:
    return {1: 24.7, 9: 1012.8, 15: 0.81}

def write_with_backoff(client: ThingLarpClient, fields: dict[int, float], max_attempts: int = 5) -> int:
    delay = 1.0
    for attempt in range(1, max_attempts + 1):
        try:
            result = client.write(fields=fields)
            return result.entry_id
        except (TransportError, ServerError) as exc:
            if attempt == max_attempts:
                raise
            logger.warning("Transient failure (attempt %d/%d): %s", attempt, max_attempts, exc)
            time.sleep(delay)
            delay = min(delay * 2.0, 30.0)
        except (AuthenticationError, ValidationError):
            logger.error("Non-retryable client error; check API key and payload")
            raise
    raise RuntimeError("Unreachable")

with ThingLarpClient(
    "thinglarp.iimarky123.io.vn",
    write_api_key="YOUR_WRITE_KEY",
    timeout=10.0,
) as client:
    entry_id = write_with_backoff(client, read_sensor())
    print("Stored entry:", entry_id)
```

For offline buffering when connectivity drops for longer intervals, accumulate readings locally and submit them together with `bulk_write`. See [Bulk writes and async](bulk-and-async.md).
