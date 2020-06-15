# Protocol for Backend-Runner Communication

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

The client initiates the connection with the backend.

This section will be expanded later.

## Ping

This section will be filled in later.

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
| `bench_hash` | string | The current hash of the benchmark repo version the runner is using |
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
| `result` | object | If `success` is `true`, the bench script's output as defined in the [specification](Benchmark-Repo-Specification) |
| `error` | string | If `success` is `false`, a string explaining what went wrong |

If no result was available, this constitutes invalid behaviour and the connection should be closed.

### `clear_result`

**Command data:** none

**Reply data:** none

If no result was available, this constitutes invalid behaviour and the connection should be closed.

## Client commands

### `send_run`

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