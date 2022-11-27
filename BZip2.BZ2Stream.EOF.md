# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).[BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).EOF

## Method Signature
```realbasic 
 Function EOF() As Boolean Implements Readable.EOF
```

## Return value
Returns `True` if the compressed stream has no more data. If the stream is not opened for reading/decompression then this method will always return `False`.

## See also
* [BZ2Stream](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).[Read](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Read)