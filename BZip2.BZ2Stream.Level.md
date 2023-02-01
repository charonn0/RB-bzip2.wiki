# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).Level

## Property declaration
```realbasic 
 Dim Level As Integer ' read-only
 ```

## Remarks
Gets the compression level for the stream. Valid levels are `Z_BEST_SPEED`(1) to `Z_BEST_COMPRESSION`(9). `0` means no compression. The compression level controls the tradeoff between compression speed and compression ratio. Faster compression results in worse compression ratios.

The compression level is set when you create a `BZ2Stream` and cannot be changed mid-stream.