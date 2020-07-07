The protocol is based on sending JSON packets and `.tar` files across a websocket connection.
Packets can be either commands or command replies.

## Packet format

Packets follow the format
```
{
    "type": <type>,
    "data": <data>
}
```
* `<type>` is the type of the packet (as string).
* `<data>` is a JSON object containing the rest of the packet data.

## Error handling

If any side detects invalid behaviour, it must close the connection.
If the runner loses connection, it may attempt to reconnect.
If the runner hasn't reconnected successfully within 10 minutes, the backend should consider it permanently disconnected.

## Initiating a connection

The client initiates the connection with the backend using the normal Websocket handshake.
This initial request, that upgrades the connection from HTTP to the Websocket-Protocol contains an
`Authorization: <runner token>` header (without the angle brackets). If this token is invalid the
backend denies the connection attempt.

Performing authentication this early allows the backend to easily block invalid runners without wasting
any resources allocating a persistent websocket connection and waiting for the client to authenticate itself.
It also simplifies runner handling, as *every* connected runner is already properly authorized to execute
benchmarks.  
The HTTP headers are already encrypted by virtue of using wss/https.

## Ping

Ping messages are quite special as websockets send their packets in-order. If we were to send pings as
normal packets, a large TAR file would block the ping packets for multiple seconds to minutes. This might
cause the server or runner to detect a timeout and close the connection.

To avoid this the websocket protocol has a special frame type for ping and pong messages. These are
sent out-of-band and therefore do not conflict with normal frames, *if the other frames are not too big*.
A large single frame may still block the ping from going through, so the backend is *required* to chunk their
tar files appropriately.

## Commands

Command and reply names follow a fixed schema:
If the command is named `name`, then the reply is named `name_reply`.

Commands are exclusive to either the runner or the backend.
There exist *no* commands that can be sent by both sides.

The timeout for replies is 10 seconds.
If no reply has been received within 10 seconds, this constitutes invalid behaviour and the connection must be closed.

## Server commands

The following schemata depict only the `<data>` part of the packet.

### `get_status`

This command should be sent frequently (e. g. every 10 seconds) by the backend.

**Command data:** none

**Reply data:**
| Name | Type | Description |
|------|------|-------------|
| `name` | string | The runner's name |
| `info` | string | A string containing additional information about the runner (e. g. system information) |
| `bench_hash` | string | (Optional) The current hash of the benchmark repo version the runner is using |
| `result_available` | bool | The result of the last run is available to download |
| `state` | string | One of `"RUN"`, `"ABORT"` or `"IDLE"` according to the runner's current state |
| `run_id` | string | (Optional) If the runner is executing a run for this backend, contains the corresponding run id |

### `get_result`

**Command data:** none

**Reply data:**
| Name | Type | Description |
|------|------|-------------|
| `run_id` | string | The id of the run the data is for |
| `success` | bool | Whether the runner successfully executed the bench script and could parse its output |
| `result` | object | If `success` is `true`, the bench script's output (see below) |
| `error` | string | If `success` is `false`, a string explaining what went wrong |

If no result was available, this constitutes invalid behaviour and the connection should be closed.

The `result` field does *not* follow the format from the [benchmark script output specification](Benchmark-Repo-Specification).
Instead, it uses a format that is easier to serialize and deserialize.

### `clear_result`

**Command data:** none

**Reply data:** none

If no result was available, this constitutes invalid behaviour and the connection should be closed.

## Client commands

### `request_run`

When the backend receives this command, it first replies normally.
Depending on the reply, it then sends 0, 1 or 2 binary websocket packets containing uncompressed `.tar` files.

**Command data:** none

**Reply data:**
| Name | Type | Description |
|------|------|-------------|
| `bench` | bool | Whether the backend will send an updated version of the benchmark repo |
| `bench_hash` | string | If `bench` is `true`, the hash of the benchmark repo version |
| `run` | bool | Whether the backend will send a run |
| `run_id` | string | If `run` is `true`, the id of the run |

If both `bench` and `run` are `true`, the benchmark repo will be sent before the run.