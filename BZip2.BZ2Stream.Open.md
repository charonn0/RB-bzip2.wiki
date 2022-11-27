# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).Open

## Method Signatures
```realbasic 
 Shared Function Open(InputStream As Readable) As BZip2.BZ2Stream
 Shared Function Open(InputStream As FolderItem) As BZip2.BZ2Stream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable, FolderItem|The existing BZip2 stream to open|

## Return value
A new instance of BZ2Stream, or Nil on error

## Remarks
Opens an existing compressed file or readable stream for decompression.

## See also
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[Read](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Read)
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[Create](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Create)
