# Redis Clone

This project is a small C++ Redis-like server that speaks RESP over TCP and implements a focused subset of Redis commands. It is designed as a learning project around network programming, request parsing, in-memory storage, persistence, and multi-threaded request handling.

## What It Does

The server accepts Redis clients such as `redis-cli`, parses RESP arrays of bulk strings, dispatches the request to a command handler, and returns a RESP-formatted reply.

It currently supports:

- String commands: `PING`, `ECHO`, `SET`, `GET`, `EXISTS`, `DEL`, `INCR`, `DECR`
- List commands: `LPUSH`, `RPUSH`, `LRANGE`
- Persistence command: `SAVE`
- Config command: `CONFIG`

The implementation is intentionally compact and does not aim to be a drop-in replacement for Redis. It is closer to a teaching/demo server with Redis-compatible wire format and a useful command subset.

## Architecture

The codebase is split into a few clear layers:

- `server.cpp` starts the TCP server, accepts clients, and runs a thread per client.
- `RESPParser.cpp` reads and validates incoming RESP requests.
- `cmds.cpp` maps command names to handlers and builds RESP responses.
- `redisstore.cpp` owns the in-memory data store and persistence logic.
- `type.cpp` and `type.h` define the RESP response types used by the server.
- `config.cpp` loads runtime settings from `config.json`.

The server flow is:

1. Read `config.json` from the current working directory.
2. Restore prior state from `state.json` if it exists and parses correctly.
3. Start the TCP listener on the configured port.
4. Spawn a background snapshot thread that periodically saves state.
5. Handle each accepted client on its own thread.

## Supported Data Model

The store keeps two internal structures:

- A key-value map for string values, with optional expiration timestamps.
- A key-to-deque map for list values.

String keys and list keys are tracked separately. The implementation does not currently model Redis type conflicts between string and list keys, so it is best to avoid reusing the same key name across the two data types.

### Expiration Behavior

String values support expiration at set time. Expired values are removed lazily when accessed.

The `SET` command accepts:

- `EX <seconds>`
- `PX <milliseconds>`
- `EXAT <unix-seconds>`
- `PXAT <unix-milliseconds>`

Note: the current implementation stores expiration internally as whole seconds, so millisecond-based options lose sub-second precision.

## Command Reference

All commands are expected to arrive as RESP arrays. For example, the logical command `SET mykey hello` is sent as a RESP array of bulk strings, not plain text.

### `PING`

- `PING` returns `PONG`
- `PING <message>` echoes the supplied message

### `ECHO`

- `ECHO <message>` returns the message as a simple string

### `SET`

- Syntax: `SET key value [EX seconds | PX milliseconds | EXAT unix-seconds | PXAT unix-milliseconds]`
- Stores a string value with optional expiry
- Returns `OK` on success

### `GET`

- Syntax: `GET key`
- Returns the value if present
- Returns a null bulk string if the key is missing or expired

### `EXISTS`

- Syntax: `EXISTS key [key ...]`
- Returns the number of keys that currently exist

### `DEL`

- Syntax: `DEL key [key ...]`
- Removes the supplied keys from either the string store or the list store
- Returns the number of keys removed

### `INCR` / `DECR`

- Syntax: `INCR key` and `DECR key`
- Treats the current string value as a signed integer
- If the key does not exist, it is created with `1` or `-1`
- Returns an integer reply

### `LPUSH` / `RPUSH`

- Syntax: `LPUSH key value [value ...]`
- Syntax: `RPUSH key value [value ...]`
- Adds values to the left or right of a list
- Returns the new list length

### `LRANGE`

- Syntax: `LRANGE key start end`
- Returns a RESP array of list elements in the requested range
- Negative indexes are supported in the common Redis style

### `SAVE`

- Syntax: `SAVE`
- Writes the current in-memory data to `state.json` in the current working directory

### `CONFIG`

- Present mainly so Redis clients and benchmarks can complete their handshake
- Currently returns a minimal hardcoded response rather than exposing the full configuration surface

## RESP Support

The server understands RESP arrays of bulk strings as its request format.

Response types are serialized using standard RESP prefixes:

- Simple strings: `+`
- Errors: `-`
- Integers: `:`
- Bulk strings: `$`
- Arrays: `*`

The server also includes a small handshake response for the `COMMAND` request so that `redis-cli` can connect successfully.

## Persistence

Persistence is file based and simple by design.

- `config.json` controls the port and snapshot interval.
- `state.json` stores the in-memory data and list state as JSON.
- On startup, the server tries to restore `state.json` from the current working directory.
- A background thread calls `SAVE` periodically using the configured snapshot period.

Important detail: the snapshot period is measured in minutes in the current implementation.

## Configuration

`config.json` must be present in the working directory before the server starts.

Example:

```json
{
	"port": 2000,
	"snapshot_period": 5
}
```

Fields:

- `port`: TCP port the server listens on
- `snapshot_period`: background save interval in minutes

## Example `state.json`

The repository includes a minimal example state file:

```json
{
	"data": {},
	"list_data": {}
}
```

## Build Requirements

The project uses CMake and requires a modern C++ toolchain.

Suggested dependencies on a Debian or Ubuntu system:

```bash
sudo apt update
sudo apt install cmake g++ nlohmann-json3-dev libboost-all-dev
```

Notes:

- C++17 or newer is recommended.
- `nlohmann/json` is used for snapshot serialization.
- Boost headers are included by the codebase.

## Build Instructions

From the project root:

```bash
cmake -S . -B build
cmake --build build
```

This generates a `redis` executable in the build output directory created by CMake.

## Run Instructions

Run the server from the repository root so it can find `config.json` and `state.json`:

```bash
./build/redis
```

The server logs the listening port once startup completes.

## Using `redis-cli`

You can connect with a standard Redis client as long as it can speak RESP over TCP:

```bash
redis-cli -p 2000
```

Example session:

```text
PING
PONG

SET mykey hello
OK

GET mykey
"hello"

LPUSH mylist a b c
(integer) 3

LRANGE mylist 0 -1
1) "c"
2) "b"
3) "a"
```

Because this is not a full Redis implementation, some advanced client commands may not be supported.

## Project Layout

```text
redis_clone/
├── CMakeLists.txt      # Build definition
├── server.cpp          # TCP server, connection handling, startup flow
├── RESPParser.cpp/.h   # RESP request parser
├── cmds.cpp/.h         # Command dispatch and handlers
├── redisstore.cpp/.h   # In-memory store and snapshot persistence
├── type.cpp/.h         # RESP response object hierarchy
├── config.cpp/.h       # Runtime configuration loader
├── common.cpp/.h       # Shared helpers and error types
├── config.json         # Runtime config example
└── state.json          # Persisted data example
```

## Known Limitations

This project intentionally keeps the implementation small. Current limitations include:

- No replication or clustering
- No authentication
- No eviction policy
- No keyspace notifications
- No transaction support
- No pub/sub support
- No TTL introspection commands
- No strict Redis type enforcement between string and list keys
- `CONFIG` is only minimally implemented
- `PX` and `PXAT` lose millisecond precision internally

## Troubleshooting

- If startup says it cannot read the config, confirm `config.json` exists in the current working directory.
- If the server starts but does not restore previous data, confirm `state.json` is valid JSON and readable.
- If a client disconnects unexpectedly, the parser likely rejected malformed RESP input.
- If you change `config.json`, restart the server to apply the new port or snapshot interval.


