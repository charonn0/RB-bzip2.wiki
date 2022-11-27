# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[Compressor](https://github.com/charonn0/RB-BZip2/wiki/BZip2.Compressor).Constructor

## Method Signature
```realbasic 
Sub Constructor(BlockSize100K As Integer = BZip2.BZ_DEFAULT_COMPRESSION, Verbosity As Integer = 0, WorkFactor As Integer = 0)
```

## Parameters
### `Constructor(Integer, Integer, Integer, Integer)`
|Name|Type|Comment|
|----|----|-------|
|BlockSize100K|Integer|Optional. The compression level for the output. Valid levels are `0` (none), or `1`(fast) to `9`(best)|
|Verbosity|Integer|Optional. The debug verbosity.|
|WorkFactor|Integer|Optional. The work factor.|

## Remarks
Constructs a new Compressor.
