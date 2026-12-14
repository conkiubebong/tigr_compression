# tigr-compression documentation

- [One-shot functions](one-shot.md): compress or decompress a whole byte list in one call.
- [Streaming](streaming.md): chunked encoders and decoders, flush, header fields, preset dictionaries.
- [Errors and limits](limits-and-errors.md): output caps, what is rejected, troubleshooting.
- [Architecture](architecture.md): source files, dependencies, running the tests.

Every function takes and returns bytes as a `list[int]` with values 0 to 255.

## Which format

| Format | Header and trailer | Functions |
|---|---|---|
| gzip | RFC 1952 member header; CRC-32 and size | `gzip_*` |
| zlib | 2-byte RFC 1950 header; Adler-32 | `zlib_*` |

There is no API here for raw DEFLATE; that is the job of `tigr-deflate`, which this module is built on.

## Platforms

`update.json` lists Windows x64 and Linux x64 as verified. Other targets have not been verified.

The [module map](../MODULE_MAP.md) lists each file and its public names.
