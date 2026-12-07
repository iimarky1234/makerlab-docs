# Apps and automation

Use ThingLarp's built-in TalkBack queues, Alerts, ThingHTTP triggers, and account session APIs to control actuators, dispatch notifications, and monitor usage from Python.

## Queue device commands with `TalkBackClient`

TalkBack stores a first-in, first-out (FIFO) queue of commands for a device. A backend service enqueues commands, and the device executes and pops the next command on its check-in interval.

Bind a `TalkBackClient` with `client.talkback(talkback_id, api_key)`:

```python
from thinglarp import ThingLarpClient

with ThingLarpClient("thinglarp.iimarky123.io.vn") as client:
    tb = client.talkback(talkback_id=7, api_key="YOUR_TALKBACK_KEY")

    # Enqueue commands (optional position controls queue order)
    cmd1 = tb.add_command("RELAY_1_ON")
    cmd2 = tb.add_command("SET_INTERVAL=30")

    # Inspect pending queue
    for cmd in tb.list_commands():
        print(cmd.id, cmd.position, cmd.command_string)

    # Fetch or update a specific command by ID
    fetched = tb.get_command(cmd2.id)
    tb.update_command(fetched.id, "SET_INTERVAL=60")

    # Execute and pop the next command from the queue
    next_cmd = tb.execute_next()
    print("Executed:", next_cmd)

    # Read the most recently executed command
    last_cmd = tb.last_executed()
    print("Last executed:", last_cmd)

    # Remove a single command or clear the entire queue
    tb.delete_command(cmd2.id)
    tb.clear_commands()
```

For `asyncio` services, `AsyncThingLarpClient.talkback(talkback_id, api_key)` returns an `AsyncTalkBackClient` with the same methods as `async` coroutines.

### Combine a channel write with TalkBack execution

To save a round trip on constrained IoT devices, pass `talkback_key` to `write`. The server records the sensor reading and returns the next queued TalkBack command in the same response:

```python
with ThingLarpClient("thinglarp.iimarky123.io.vn", write_api_key="YOUR_WRITE_KEY") as client:
    result = client.write(
        field1=27.8,
        field9=1009.5,
        talkback_key="YOUR_TALKBACK_KEY",
    )
    print("Write and TalkBack response:", result)
```

## Send alerts

Dispatch an alert with `send_alert`. Pass `alerts_api_key` on the client constructor, on the method call, or via the `THINGLARP_ALERTS_API_KEY` environment variable:

```python
from thinglarp import ThingLarpClient

with ThingLarpClient(
    "thinglarp.iimarky123.io.vn",
    alerts_api_key="YOUR_ALERTS_KEY",
) as client:
    alert = client.send_alert(
        subject="Greenhouse temperature threshold exceeded",
        body="Channel 42 field1 reached 38.4 C at 14:20 UTC.",
    )
    print("Alert result:", alert)
```

## Trigger ThingHTTP requests

Execute a configured ThingHTTP action by its API key and pass optional replacement parameters:

```python
with ThingLarpClient("thinglarp.iimarky123.io.vn") as client:
    response = client.trigger_thinghttp(
        api_key="YOUR_THINGHTTP_KEY",
        params={"sensor": "north-bay", "value": "38.4"},
    )
    print("ThingHTTP response:", response)
```

## Authenticate a user session and inspect usage

Endpoints that inspect the signed-in account (`me` and `account_usage`) use session cookies established by `login`. Call `logout` when finished.

```python
from thinglarp import ThingLarpClient

with ThingLarpClient("thinglarp.iimarky123.io.vn") as client:
    profile = client.login("operator@example.com", "YOUR_PASSWORD")
    print("Signed in as:", profile)

    current = client.me()
    usage = client.account_usage()
    print("Current user:", current)
    print("Account usage:", usage)

    client.logout()
```
