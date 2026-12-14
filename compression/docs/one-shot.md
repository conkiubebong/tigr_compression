# One-shot functions

All of these are imported from `compression`.

| Function | Result |
|---|---|
| `gzip_compress_bytes(data)` | one gzip member at level 6 |
| `gzip_compress_level(data, level)` | one gzip member at level 0 to 9 |
| `gzip_decompress_bytes(data, max_output)` | the content of all members |
| `gzip_decompress(b64)` | `str`: Base64 input, UTF-8 output |
| `zlib_compress_bytes(data)` | one zlib stream at level 6 |
| `zlib_compress_level(data, level)` | one zlib stream at level 0 to 9 |
| `zlib_decompress_bytes(data, max_output)` | the content of exactly one stream |

Level 0 stores the data without compressing it, 9 compresses hardest, and -1 means 6. Any other value raises `ValueError`.

## Gzip and zlib

```tigr
from compression import gzip_compress_level, gzip_decompress_bytes, zlib_compress_level, zlib_decompress_bytes

def main() -> None:
    data: list[int] = [65] * 1000
    gz: list[int] = gzip_compress_level(data, 9)
    z: list[int] = zlib_compress_level(data, 1)
    print(len(data), len(gz), len(z))
    print(gzip_decompress_bytes(gz, len(data)) == data)
    print(zlib_decompress_bytes(z, len(data)) == data)

main()
```

`max_output` is required. Decoding raises `ValueError` as soon as the output would pass it. See [Errors and limits](limits-and-errors.md).

## The gzip header written here

The same input and level always give the same bytes: the modification time is 0, the OS byte is 255 (unknown), and there is no file name or comment. To set those fields use [`GzipEncoder.set_header`](streaming.md#gzip-header-fields).

## Concatenated gzip members

`gzip_decompress_bytes` reads every member and joins the results. `max_output` caps the total. Anything after a member that is not another member, including zero padding, is an error.

```tigr
from compression import gzip_compress_bytes, gzip_decompress_bytes

def main() -> None:
    both: list[int] = gzip_compress_bytes([97, 98])
    both.extend(gzip_compress_bytes([99]))
    print(gzip_decompress_bytes(both, 100))    # [97, 98, 99]

main()
```

`zlib_decompress_bytes` accepts one stream only: trailing bytes and streams that need a preset dictionary raise `ValueError`. Use a [streaming decoder](streaming.md) for those.

## Base64 text

`gzip_decompress` decodes Base64, decompresses, and checks that the result is valid UTF-8.

```tigr
from compression import gzip_decompress

def main() -> None:
    print(gzip_decompress("H4sIAAAAAAACCgvJTC8CADZamrYEAAAA"))    # Tigr

main()
```

It has **no output cap**. For input you do not trust, decode the Base64 yourself and call `gzip_decompress_bytes` with a limit.
