# tigr-compression

Gzip (RFC 1952) and zlib (RFC 1950) compression and decompression for Tigr, one-shot or streaming. Decoders verify CRC-32 or Adler-32 and take an output cap against decompression bombs. Tested on Windows x64 and Linux x64.

## Install

```
daomai install tigr-compression
```

## Quick start

```tigr
from compression import gzip_compress_bytes, gzip_decompress_bytes

def main() -> None:
    data: list[int] = [72, 101, 108, 108, 111]    # "Hello"
    packed: list[int] = gzip_compress_bytes(data)
    print(gzip_decompress_bytes(packed, 1048576) == data)

main()
```

Data is a `list[int]` of bytes (0 to 255).

## Imports

| Import | Gives | Page |
|---|---|---|
| `compression` | one-shot gzip and zlib functions | [One-shot functions](compression/docs/one-shot.md) |
| `compression` | streaming encoders and decoders | [Streaming](compression/docs/streaming.md) |

Full index: [compression/docs/README.md](compression/docs/README.md). Licence: MIT or Apache-2.0.
