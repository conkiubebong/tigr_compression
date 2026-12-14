# Streaming

The four streaming objects do no I/O. You pass chunks to `feed`, which returns the output those chunks complete (possibly an empty list), and you end with `finish`.

| Create with (from `compression`) | Class | `finish()` returns |
|---|---|---|
| `gzip_encoder(level)` | `GzipEncoder` | the last bytes and the trailer |
| `zlib_encoder(level)` | `ZlibEncoder` | the last bytes and the trailer |
| `gzip_decoder(max_output, multi)` | `GzipDecoder` | nothing; raises if the input is incomplete |
| `zlib_decoder(max_output)` | `ZlibDecoder` | nothing; raises if the input is incomplete |

## Compress and decompress in chunks

```tigr
from compression import GzipDecoder, GzipEncoder, gzip_decoder, gzip_encoder

def main() -> None:
    data: list[int] = [97, 98, 99] * 10000
    enc: GzipEncoder = gzip_encoder(6)
    packed: list[int] = []
    for i in range(0, len(data), 4096):
        packed.extend(enc.feed(data[i:i + 4096]))
    packed.extend(enc.finish())

    dec: GzipDecoder = gzip_decoder(1000000, True)
    out: list[int] = []
    for i in range(0, len(packed), 16):
        out.extend(dec.feed(packed[i:i + 16]))
    dec.finish()
    print(out == data, dec.total_out())

main()
```

Always call a decoder's `finish`: it is what detects a truncated stream. The CRC-32 or Adler-32 check happens only when the trailer arrives, so output returned by earlier `feed` calls is not yet verified.

Call an encoder's `finish` once, and do not call `feed` after it.

## Flush

Encoders return output in whole blocks, so a small chunk may return nothing. `flush(2)` (sync) pushes out everything fed so far, so the receiver can decode it now. `flush(3)` (full) also drops the history, so decoding can restart from that point. Use `finish`, not `flush`, to end a stream.

```tigr
from compression import ZlibDecoder, ZlibEncoder, zlib_decoder, zlib_encoder

def main() -> None:
    enc: ZlibEncoder = zlib_encoder(6)
    dec: ZlibDecoder = zlib_decoder(1000)
    message: list[int] = enc.feed([104, 105])
    message.extend(enc.flush(2))
    print(dec.feed(message))    # [104, 105]
    tail: list[int] = enc.finish()
    dec.feed(tail)
    dec.finish()

main()
```

## Gzip header fields

`set_header(mtime, os_code, name, comment)` must be called before the first `feed`. `mtime` is Unix seconds (0 to 4294967295), `os_code` is 0 to 255, and `name` and `comment` are byte lists without a zero byte; an empty list leaves the field out.

```tigr
from compression import GzipEncoder, gzip_encoder

def main() -> None:
    enc: GzipEncoder = gzip_encoder(6)
    enc.set_header(1700000000, 3, [97, 46, 116, 120, 116], [])    # "a.txt", OS 3 (Unix)
    packed: list[int] = enc.feed([104, 105])
    packed.extend(enc.finish())
    print(len(packed))

main()
```

The decoder accepts members with extra fields, names, comments and a header CRC, but does not return their values. `gzip_header_length` gives the size of a header, or -1 when more bytes are needed. Import it from the submodule:

```tigr
from compression import gzip_compress_bytes
from compression.compression_stream import gzip_header_length

def main() -> None:
    packed: list[int] = gzip_compress_bytes([104, 105])
    print(gzip_header_length(packed))    # 10

main()
```

## One member or many

With `multi=True` a gzip decoder reads concatenated members. With `multi=False` it stops after the first, and `unused()` returns the bytes that followed. A zlib decoder always stops at the end of its stream and returns later bytes from `unused()`.

```tigr
from compression import GzipDecoder, gzip_compress_bytes, gzip_decoder

def main() -> None:
    packed: list[int] = gzip_compress_bytes([97])
    packed.extend([1, 2, 3])
    dec: GzipDecoder = gzip_decoder(100, False)
    print(dec.feed(packed))    # [97]
    dec.finish()
    print(dec.unused())        # [1, 2, 3]

main()
```

`finished()` on a decoder is true when the input so far ends at a complete gzip member, or when the zlib trailer has been read.

## Preset dictionary (zlib)

Both sides must use the same bytes. Set it before the first `feed`.

```tigr
from compression import ZlibDecoder, ZlibEncoder, zlib_decoder, zlib_encoder

def main() -> None:
    words: list[int] = [104, 101, 108, 108, 111, 32, 119, 111, 114, 108, 100]
    enc: ZlibEncoder = zlib_encoder(9)
    enc.set_dictionary(words)
    packed: list[int] = enc.feed(words)
    packed.extend(enc.finish())
    dec: ZlibDecoder = zlib_decoder(100)
    dec.set_dictionary(words)
    print(dec.feed(packed) == words)
    dec.finish()

main()
```

A decoder without the dictionary, or with a different one, raises `ValueError`.
