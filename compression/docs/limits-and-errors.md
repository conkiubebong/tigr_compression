# Errors and limits

Bad input and exceeded limits raise `ValueError`.

## Output cap

A few kilobytes can expand to many megabytes, so every decoder takes `max_output` (except `gzip_decompress`, see [Base64 text](one-shot.md#base64-text)). For a gzip stream it caps the total over all members. A negative value is an error.

```tigr
from compression import gzip_compress_level, gzip_decompress_bytes

def main() -> None:
    bomb: list[int] = gzip_compress_level([0] * 1000000, 9)
    print(len(bomb))
    try:
        gzip_decompress_bytes(bomb, 65536)
    except ValueError as e:
        print(str(e))

main()
```

The streaming decoders also have a `max_ratio` field, passed on to the DEFLATE decoder. It is 0 (off) by default. When positive, decoding fails once the output passes about `max_ratio` times the compressed bytes read, plus a 4096-byte allowance. Set it before the first `feed`.

```tigr
from compression import GzipDecoder, gzip_compress_level, gzip_decoder

def main() -> None:
    bomb: list[int] = gzip_compress_level([0] * 1000000, 9)
    dec: GzipDecoder = gzip_decoder(10000000, True)
    dec.max_ratio = 20
    try:
        dec.feed(bomb)
    except ValueError as e:
        print(str(e))

main()
```

## After an error

A decoder that raised while decoding is dead: later `feed` or `finish` calls raise again. Create a new one.

## What is rejected

| Input | Where |
|---|---|
| Wrong magic, method or reserved flags; bad header CRC | gzip |
| Invalid header check, method or window size | zlib |
| CRC-32, size or Adler-32 mismatch | both |
| Truncated stream | `finish` and the one-shot decoders |
| Bytes after the data that are not another member | `gzip_decompress_bytes`; streaming gzip with `multi=True` |
| Any trailing bytes, or a preset dictionary | `zlib_decompress_bytes` |
| Gzip header longer than 1 MiB and still incomplete | `GzipDecoder` |
| List items outside 0 to 255 | encoders and the one-shot decoders |
| Level other than -1 or 0 to 9 | encoders |

Messages start with `tigr-compression:`, or with `tigr-deflate:` when the error is in the compressed data or an output limit.

## Troubleshooting

- **The encoder returns empty lists.** Output comes in whole blocks. Call `finish`, or [`flush(2)`](streaming.md#flush).
- **`zlib_decompress_bytes` fails on a `.gz` file.** Gzip and zlib are different formats; use the `gzip_*` functions.
- **The build cannot find `deflate_encoder` or `deflate.deflate_encoder`.** The installed `tigr-compression` and `tigr-deflate` use different source layouts. Install releases of both that match; see [Dependencies](architecture.md#dependencies).
