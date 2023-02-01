# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).BZ2Stream

## Class Declaration
```realbasic
 Protected Class BZ2Stream
 Implements Readable,Writeable
```

## Remarks
This represents a data stream that was/will be compressed using BZip2.

A BZ2Stream has a reference to a `Writeable` object to which all compressed output is ultimately written; this is the "output stream". A corresponding `Readable` object is the ultimate source for all compressed input; this is the "input stream".

Typically, when compressing you only specify the output stream and when decompressing only the input stream. However both may be used simultaneously. This can be useful if you need to read and write both compressed and uncompressed bytes from a single stream (e.g. a zip stream), or to create one end of a (de)compressed "pipe" by using two distinct streams.

This class implements the [Readable](http://docs.xojo.com/index.php/Readable) and [Writeable](http://docs.xojo.com/index.php/Writeable) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Close)
* [Constructor](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Constructor)
* [EOF](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.EOF)
* [Flush](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Flush)
* [IsReadable](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.IsReadable)
* [IsWriteable](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.IsWriteable)
* [LastError](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.LastError)
* [Lookahead](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Lookahead)
* [Read](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Read)
* [ReadLine](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.ReadLine)
* [ReadError](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.ReadError)
* [Write](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Write)
* [WriteLine](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.WriteLine)
* [WriteError](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.WriteError)

## Properties
* [BufferedReading As Boolean](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.BufferedReading)
* [Level As Integer](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Level)
* [TotalIn As UInt64](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.TotalIn)
* [TotalOut As UInt64](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.TotalOut)

## Shared Methods
* [Create](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Create)
* [CreatePipe](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.CreatePipe)
* [Open](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Open)

## Example
This example creates an in-memory compression stream by calling [Constructor(MemoryBlock)](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Constructor), and writes some data that will be compressed using GZip at maximum compression:

```realbasic
  Dim output As New MemoryBlock(0)
  Dim compressor As New BZip2.BZ2Stream(output)
  compressor.Write("Hello, world!")
  compressor.Close
```
