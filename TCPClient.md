`TCPClient` is a subclass of `pex.proto.tcp` module which is intended in providing TCP protocol implementation.

```python
from pex.proto.tcp import TCPClient


class Example(TCPClient):
    pass
```

## Methods

### `open_tcp(host, port, timeout=10)`

Open TCP connection with `host` and `port`.

* `host` - Host to connect to.
* `port` - Port to connect to.
* `timeout` - Connection timeout.

```python
open_tcp('127.0.0.1', 8888)
```

Returns object of `TCPSocket`.