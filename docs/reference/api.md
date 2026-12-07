# API reference

Complete reference for the `thinglarp` Python SDK, generated directly from the package source docstrings.

## Module-level helpers

These functions are exported at the top level of `thinglarp` and read defaults from environment variables documented in [Installation](../getting-started/installation.md):

| Function | Purpose |
| --- | --- |
| `thinglarp.write(...)` | Write one feed entry using a short-lived `ThingLarpClient`. |
| `thinglarp.read_feeds(...)` | Query channel feeds using a short-lived `ThingLarpClient`. |
| `thinglarp.read_last_field(...)` | Fetch the latest value for a single field number. |

## Synchronous HTTP clients

::: thinglarp.ThingLarpClient

::: thinglarp.ChannelClient

::: thinglarp.TalkBackClient

## Asynchronous HTTP clients

::: thinglarp.AsyncThingLarpClient

::: thinglarp.AsyncChannelClient

::: thinglarp.AsyncTalkBackClient

## MQTT client

::: thinglarp.ThingLarpMQTT

## Models

::: thinglarp.models

## Exceptions

::: thinglarp.exceptions
