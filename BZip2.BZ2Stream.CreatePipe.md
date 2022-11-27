# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).CreatePipe

## Method Signature
```realbasic 
 Shared Function CreatePipe(InputStream As Readable, OutputStream As Writeable, CompressionLevel As Integer = BZip2.Z_DEFAULT_COMPRESSION) As BZip2.BZ2Stream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|`Readable`|Compressed input will be read from this object|
|OutputStream|`Writeable`|Compressed output will be written to this object|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are `1`(fast) to `9`(best)|

## Return value
A new instance of BZ2Stream, or Nil on error

## Remarks
Creates a compressed pipe from two endpoints, or a readable and writeable stream if both endpoints represent the same stream.

## See also
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[Create](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Create)
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[Open](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Open)
