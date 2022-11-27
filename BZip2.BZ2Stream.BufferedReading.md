# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).BufferedReading

## Property declaration
```realbasic 
 Dim BufferedReading As Boolean
 ```

## Remarks
When `False`, [BZ2Stream.Read(Count)](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Read) will read `Count` **compressed** bytes and return zero or more (possibly _a lot_ more) **decompressed** bytes. The decompressor will emit zero bytes if no output can be generated without further input; users should continue reading until [`EOF=True`](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.EOF) even if zero bytes are returned.

When `True` (default), `BZ2Stream.Read(Count)` will return either exactly `Count` **decompressed** bytes, buffering any leftovers in memory until the next call to `BZ2Stream.Read(Count)`; or, fewer than `Count` bytes if there is not enough bytes left to read from the stream.