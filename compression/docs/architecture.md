# Architecture

This module adds the gzip and zlib framing, the checksums and the limits. DEFLATE itself comes from `tigr-deflate`.

| File | Contains |
|---|---|
| `__init__.tg` | public entry point: gzip one-shot and Base64 functions, re-exports |
| `compression_stream.tg` | the four streaming classes and `gzip_header_length` |
| `compression_zlib.tg` | zlib one-shot functions |
| `compression_checks.tg` | `crc32_range`, `adler32_range`, `CRC_TABLES` |

## Range checksums

`crc32_range(previous, data, start, end)` and `adler32_range(previous, data, start, end)` extend a checksum over `data[start:end]` without copying it. Start CRC-32 from 0 and Adler-32 from 1. `CRC_TABLES` is the lookup table used by `crc32_range`.

```tigr
from compression.compression_checks import adler32_range, crc32_range

def main() -> None:
    data: list[int] = [49, 50, 51, 52, 53, 54, 55, 56, 57]    # "123456789"
    print(crc32_range(0, data, 0, 9))      # 3421780262
    print(adler32_range(1, data, 0, 9))    # 152961502

main()
```

## Dependencies

- `tigr-deflate`: `deflate` and `deflate.deflate_encoder`. The second import needs a `tigr-deflate` with the `deflate/` folder layout.
- `tigr-base64`: `base64`, for `gzip_decompress`.
- `tigr-bytesutil`: needed by `tigr-deflate`.

## Tests

With `tigr-deflate`, `tigr-base64` and `tigr-bytesutil` checked out next to this repository:

```
powershell -NoProfile -ExecutionPolicy Bypass -File tests/run_tests.ps1
```

Add `-Differential` to exchange files with Go's zlib and gzip in both directions (needs Go), and `-Rust` to do the same against C zlib (needs cargo). `-Daomai PATH` selects the compiler. `tests/bench.tg` measures gzip speed on a file given as its argument.
