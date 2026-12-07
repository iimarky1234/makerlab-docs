# Installation

Install `thinglarp` from PyPI or from a local checkout. The base package provides synchronous and asynchronous HTTP clients. Add the `[mqtt]` extra for MQTT publishing and subscribing.

## Package installation

Choose the installer that matches your environment:

=== "pip"

    ```bash
    pip install thinglarp
    ```

=== "pip (with MQTT)"

    ```bash
    pip install "thinglarp[mqtt]"
    ```

=== "uv"

    ```bash
    uv add thinglarp
    ```

=== "uv (with MQTT)"

    ```bash
    uv add "thinglarp[mqtt]"
    ```

## Editable local installation

If you are developing against a local repository checkout of `thinglarp`, install it in editable mode:

=== "Core SDK"

    ```bash
    pip install -e .
    ```

=== "SDK with MQTT and docs tools"

    ```bash
    pip install -e ".[mqtt,docs]"
    ```

## Optional extras

| Extra | Purpose |
| --- | --- |
| `mqtt` | Adds the MQTT transport dependency required by `ThingLarpMQTT`. Importing `ThingLarpMQTT` without this extra raises `MqttDependencyError` when you instantiate or connect a client. |
| `docs` | Installs `mkdocs-material` and `mkdocstrings[python]` to build and serve this documentation locally. |

## Environment variables

`ThingLarpClient`, `AsyncThingLarpClient`, and the module-level helpers (`thinglarp.write`, `thinglarp.read_feeds`, `thinglarp.read_last_field`) read defaults from environment variables when constructor arguments are omitted. Explicit constructor arguments and per-call keyword overrides always take precedence over environment variables.

| Variable | Default | Description |
| --- | --- | --- |
| `THINGLARP_URL` | `http://localhost:3000` | Base URL of your ThingLarp server. Bare domains such as `thinglarp.iimarky123.io.vn` resolve to `https://thinglarp.iimarky123.io.vn` automatically. |
| `THINGLARP_WRITE_API_KEY` | None | Default channel write API key used by `write` and `bulk_write`. |
| `THINGLARP_READ_API_KEY` | None | Default channel read API key used by `read_feeds`, `read_last_feed`, `read_field`, `read_last_field`, `read_status`, and `export_csv`. |
| `THINGLARP_USER_API_KEY` | None | User API key required to list, create, update, clear, or delete channels. |
| `THINGLARP_ALERTS_API_KEY` | None | Alerts API key used by `send_alert`. |

Set these variables in your shell before running a script:

```bash
export THINGLARP_URL="thinglarp.iimarky123.io.vn"
export THINGLARP_WRITE_API_KEY="YOUR_WRITE_KEY"
export THINGLARP_READ_API_KEY="YOUR_READ_KEY"
export THINGLARP_USER_API_KEY="YOUR_USER_KEY"
export THINGLARP_ALERTS_API_KEY="YOUR_ALERTS_KEY"
```

!!! note "URL normalization"
    If you pass a bare host name such as `thinglarp.iimarky123.io.vn`, the client prepends `https://`. To connect to a local HTTP instance, pass the explicit scheme such as `http://localhost:3000` or `http://127.0.0.1:3000`.

## Verify connectivity

Run a health and configuration check against your server:

```python
from thinglarp import ThingLarpClient

with ThingLarpClient() as client:
    print("Health:", client.health())
    config = client.server_config()
    print("Server config:", config)
```

Continue to the [Quickstart](quickstart.md) to create a channel, send telemetry, and receive live MQTT updates.
