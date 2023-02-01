# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).Lookahead

## Method Signature
```realbasic 
 Function Lookahead(encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The decompressed data that is still in the read buffer.

## Remarks
This method returns the contents of the read buffer if [`BufferedReading`](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.BufferedReading) is `True` (the default). If the read buffer has fewer than two bytes remaining in it then a new chunk of data is read into the buffer.

## See also
* [BZ2Stream.Read](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Read)
* [BZ2Stream.ReadLine](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.ReadLine)
