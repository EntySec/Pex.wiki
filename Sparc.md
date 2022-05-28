`Sparc` is a subclass of `pex.arch` module which is intended in providing implementations of some sparc architecture features.

```python
from pex.arch import Sparc


class Example(Sparc):
    pass
```

## Constants

### `registers[reg]`

Get register number from register name.

* `reg` - Register name.

```python
registers['l1']
```

## Methods

### `sethi(const, dest)`

Pack `sethi` sparc assembler instruction.

* `const` - Const, address can be.
* `dest` - Destination register name.

```python
sethi(0xff, 'l1')
```

### `ori(src, const, dest)`

Pack `ori` sparc assembler instruction.

* `src` - Source register name.
* `const` - Const, address can be.
* `dest` - Destination register name.

```python
ori('l1', 'l2', 0xff)
```

### `set(const, dest)`

Pack sparc assembler instruction `sethi` or `ori` depending on `const` size.

* `const` - Const, address can be.
* `dest` - Destination register name.

```python
set(0xff, 'l1')
```

### `set_dword(const, dest)`

Pack sparc assembler instruction `sethi` and `ori` with `const` as double word.

* `const` - Const, address can be.
* `dest` - Destination register name.

```python
set_dword(0xff, 'l1')
```