# Module map

## Capabilities

Install `tigr_compression` with `daomai install tigr_compression`.

| Capability | API | Import | Verified targets |
| --- | --- | --- | --- |
| Streaming gzip decode (multi-member, output cap, CRC-32, ISIZE) | `gzip_decoder`, `GzipDecoder.feed`, `finish`, `finished`, `unused`, `total_out`, `gzip_header_length` | `compression` (`gzip_header_length`: `compression.compression_stream`) | windows-x64, linux-x64 |
| Streaming zlib decode (window, dictionary, Adler-32) | `zlib_decoder`, `ZlibDecoder.set_dictionary`, `feed`, `finish`, `finished`, `unused`, `total_out` | `compression` | windows-x64, linux-x64 |
| Streaming encoders with flush | `zlib_encoder`, `ZlibEncoder`, `gzip_encoder`, `GzipEncoder.set_header` | `compression` | windows-x64, linux-x64 |
| One-shot zlib | `zlib_compress_bytes`, `zlib_compress_level`, `zlib_decompress_bytes` | `compression` | windows-x64, linux-x64 |
| One-shot gzip | `gzip_compress_bytes`, `gzip_compress_level`, `gzip_decompress_bytes`, `gzip_decompress` | `compression` | windows-x64, linux-x64 |
| Range checksums | `crc32_range`, `adler32_range`, `CRC_TABLES` | `compression.compression_checks` | windows-x64, linux-x64 |

User documentation: [docs/README.md](docs/README.md).

## Source ownership

- `__init__.tg`: gzip one-shot API, Base64 text API, re-exports of the zlib functions and streaming classes.
- `compression_stream.tg`: the four streaming classes and the gzip header parser.
- `compression_zlib.tg`: one-shot zlib API.
- `compression_checks.tg`: CRC-32 and Adler-32 over buffer ranges.

## Dependencies

- `__init__.tg` -> `base64` (`tigr_base64`), `compression_stream`, `compression_zlib`
- `compression_stream.tg` -> `deflate`, `deflate.deflate_encoder` (`tigr_deflate`), `compression_checks`
- `compression_zlib.tg` -> `compression_stream`
- `tigr_bytesutil` is required at run time by `tigr_deflate` (legacy hexadecimal API).

Consumers in the ecosystem that import submodules by their old top-level names (`compression_stream`, `compression_checks`): `tigr_http`, `tigr_tar`. They need `compression.compression_stream` and `compression.compression_checks` with this layout.
