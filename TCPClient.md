`TCPClient` is a subclass of `pex.proto.tcp` module which is intended in providing TCP protocol implementation.

```python
from pex.proto.tcp import TCPClient


class Example(TCPClient):
    pass
```

## Methods

### `open_tcp(host, port, timeout=10)`

Get TCP object with `host` and `port`.

* `host` - Host to connect to.
* `port` - Port to connect to.
* `timeout` - Connection timeout.

```python
open_tcp('127.0.0.1', 8888)
```

Returns object of `TCPSocket`.

## `TCPSocket`

An object that being returned by `open_tcp`, represents a native TCP implementation.

```python
client = open_tcp('127.0.0.1', 8888)
```

### `connect()`

Connect to TCP pair which was declared by `open_tcp(host, port, timeout=10)`.

```python
connect()
```

Returns object of `None`, in case of error raises `RuntimeError` with trailing message.

### `disconnect()`

Disconnect connected TCP pair which was declared by `open_tcp(host, port, timeout=10)`.

```python
disconnect()
```

Returns object of `None`, in case of error raises `RuntimeError` with trailing message.

### `send(data)`

Send data to connected socket.

* `data` - Data of `bytes` to send.

```python
send(b'abcd')
```

Returns object of `None`, in case of error raises `RuntimeError` with trailing message.

### `recv(size)`

Recieve data from connected socket.

* `size` - Size of `int`, bytes to recieve.

Returns object of `bytes`, in case of error raises `RuntimeError` with trailing message.