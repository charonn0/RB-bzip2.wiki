# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).Decompressor

## Class Declaration
```realbasic
 Protected Class Decompressor
```

## Remarks
This class performs decompression of a `BZip2` stream. If you don't need low-level control over the decompression process then the easier to use [BZ2Stream class](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream) should be preferred.

## Methods
* [Avail_In](https://github.com/charonn0/RB-BZip2/wiki/BZip2.bz2Engine.Avail_In)
* [Avail_Out](https://github.com/charonn0/RB-BZip2/wiki/BZip2.bz2Engine.Avail_Out)
* [Constructor](https://github.com/charonn0/RB-BZip2/wiki/BZip2.Decompressor.Constructor)
* [Decompress](https://github.com/charonn0/RB-BZip2/wiki/BZip2.Decompressor.Decompress)
* [IsOpen](https://github.com/charonn0/RB-BZip2/wiki/BZip2.bz2Engine.IsOpen)
* [LastError](https://github.com/charonn0/RB-BZip2/wiki/BZip2.bz2Engine.LastError)
* [Total_In](https://github.com/charonn0/RB-BZip2/wiki/BZip2.bz2Engine.Total_In)
* [Total_Out](https://github.com/charonn0/RB-BZip2/wiki/BZip2.bz2Engine.Total_Out)

## Example
This example decompresses a string:

```realbasic
  Dim bzstring As String ' assume a bzipped string 
  Dim inf As New BZip2.Decompressor()
  Dim uncompressed As String = inf.Decompress(bzstring)
```