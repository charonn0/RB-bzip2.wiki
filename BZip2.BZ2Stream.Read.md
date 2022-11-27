# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).Read

## Method Signature
```realbasic 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String Implements Readable.Read
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of bytes to read (see notes)|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The decompressed data. 

## Remarks
This method reads from the compressed stream. 

If [`BufferedReading`](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.BufferedReading) is `True` (the default) then this method will read as many compressed bytes as are necessary  to produce exactly `count` decompressed bytes (or until [EOF](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.EOF) if there are fewer than `count` decompressed bytes remaining in the stream). 

If `BufferedReading` is `False` then exactly `count` compressed bytes are read and fed into the decompressor. Any decompressed output is returned: depending on the size of the read request and the state of the decompressor this method might return zero bytes. A zero-length return value does not indicate an error or the end of the stream; continue to `Read` from the stream until [EOF=True](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.EOF).

## See also
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[EOF](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.EOF)
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[Open](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Open)
