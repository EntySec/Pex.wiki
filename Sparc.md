`Sparc` is a subclass of `pex.arch` module which is intended in providing implementations of some sparc architecture features.

```python
from pex.arch import Sparc


class Example(Sparc):
    pass
```

## `sethi(const, dest)`

* `const` - Const, address can be.
* `dest` - Destination register name.

```python
sethi(0xff, 'l1')
```

## `ori(src, const, dest)`

* `src` - Source register name.
* `const` - Const, address can be.
* `dest` - Destination register name.

```python
ori('l1', 'l2', 0xff)
```

## `set(const, dest)`

* `const` - Const, address can be.
* `dest` - Destination register name.

```python
set(0xff, 'l1')
```

## `set_dword(const, dest)`

* `const` - Const, address can be.
* `dest` - Destination register name.

```python
set_dword(0xff, 'l1')
```