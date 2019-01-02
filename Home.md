## Introduction
[BZip2](http://www.BZip2.net/) is the reference implementation for the [BZip2](https://en.wikipedia.org/wiki/BZip2) compression algorithm. BZip2 is the algorithm used by the [gzip](https://tools.ietf.org/html/rfc1952) container format, the the [zip](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT) archive format, and [HTTP compression](https://tools.ietf.org/html/rfc7694).

**RB-BZip2** is a BZip2 [binding](http://en.wikipedia.org/wiki/Language_binding) for Realbasic and Xojo projects.

## Hilights
* Read and write compressed file or memory streams using a simple [BinaryStream work-alike](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream).
* [Read](https://github.com/charonn0/RB-BZip2/wiki/PKZip.ZipReader) and [write](https://github.com/charonn0/RB-BZip2/wiki/PKZip.ZipWriter) zip archives (.zip)
* Read and write [gzip](https://github.com/charonn0/RB-BZip2/wiki/BZip2.GBZ2Stream) (.gz) files with seek/rewind
* [Read](https://github.com/charonn0/RB-BZip2/wiki/USTAR.TarReader) and [write](https://github.com/charonn0/RB-BZip2/wiki/USTAR.TarWriter) tape archive (.tar) files, with or without gzip compression.
* Supports gzip, BZip2, and raw BZip2 compressed streams

## Getting started
This project provides several different ways to use BZip2. 

### Utility methods
The easiest way to use this project are the utility methods in the BZip2 module: 

* [**`BZip2`**](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZip2)
* [**`Decompress`**](https://github.com/charonn0/RB-BZip2/wiki/BZip2.Decompress)
* [**`GZip`**](https://github.com/charonn0/RB-BZip2/wiki/BZip2.GZip)
* [**`GUnZip`**](https://github.com/charonn0/RB-BZip2/wiki/BZip2.GUnZip)

All of these methods are overloaded with several useful variations on input and output parameters. All variations follow either this signature:

```vbnet
 function(source, destination, options[...]) As Boolean
```
or this signature:
```vbnet
 function(source, options[...]) As MemoryBlock
```

where `source` is a `MemoryBlock`, `FolderItem`, or an object which implements the `Readable` interface; and `destination` (when provided) is a `FolderItem` or an object which implements the `Writeable` interface. Methods which do not have a `Destination` parameter return output as a `MemoryBlock` instead. Refer to the [examples](https://github.com/charonn0/RB-BZip2/wiki#more-examples) below for demonstrations of some of these functions.

Additional optional arguments may be passed, to control the compression level, strategy, dictionary, and encoding. For example, `GZip` and `GUnZip` are just wrappers around `BZip2` and `Decompress` with options that specify the gzip format.

### BZ2Stream class
The second way to use BZip2 is with the [`BZ2Stream`](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream) class. The `BZ2Stream` is a `BinaryStream` work-alike, and implements both the `Readable` and `Writeable` interfaces. Anything [written](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Write) to a `BZ2Stream` is compressed and emitted to the output stream (another `Writeable`); [reading](https://github.com/charonn0/RB-BZip2/wiki/BZip2.BZ2Stream.Read) from a `BZ2Stream` decompresses data from the input stream (another `Readable`).

Instances of `BZ2Stream` can be created from MemoryBlocks, FolderItems, and objects that implement the `Readable` and/or `Writeable` interfaces. For example, creating an in-memory compression stream from a zero-length MemoryBlock and writing a string to it:

```vbnet
  Dim output As New MemoryBlock(0)
  Dim z As New BZip2.BZ2Stream(output) ' zero-length creates a compressor
  z.Write("Hello, world!")
  z.Close
```
The string will be processed through the compressor and written to the `output` MemoryBlock. To create a decompressor pass a MemoryBlock whose size is > 0 (continuing from above):

```vbnet
  z = New BZip2.BZ2Stream(output) ' output contains the compressed string
  MsgBox(z.ReadAll) ' read the decompressed string
```

### Decompressor and Compressor classes
The third and final way to use this project is through the [Decompressor](https://github.com/charonn0/RB-BZip2/wiki/BZip2.Decompressor) and [Compressor](https://github.com/charonn0/RB-BZip2/wiki/BZip2.Compressor) classes. These classes provide a low-level wrapper to the BZip2 API. All compression and decompression done using the `BZ2Stream` class or the utility methods is ultimately carried out by an instance of `Compressor` and `Decompressor`, respectively.

```vbnet
  Dim d As New BZip2.Compressor()
  Dim data As MemoryBlock = d.BZip2("H")
  data = data + d.BZip2("el")
  data = data + d.BZip2("lo", BZip2.Z_FINISH)
  
  Dim i As New BZip2.Decompressor()
  data = i.Decompress(data)
  MsgBox(data)
```

## More examples
This example compresses and decompresses a MemoryBlock using BZip2 compression:
```vbnet
  Dim data As MemoryBlock = "Potentially very large MemoryBlock goes here!"
  Dim comp As MemoryBlock = BZip2.BZip2(data)
  Dim dcmp As MemoryBlock = BZip2.Decompress(comp)
```

This example compresses and decompresses a MemoryBlock using GZip:
```vbnet
  Dim data As MemoryBlock = "Potentially very large MemoryBlock goes here!"
  Dim comp As MemoryBlock = BZip2.GZip(data)
  Dim dcmp As MemoryBlock = BZip2.GUnZip(comp)
```

This example gzips a file:

```vbnet
  Dim src As FolderItem = GetOpenFolderItem("") ' a file to be gzipped
  Dim dst As FolderItem = src.Parent.Child(src.Name + ".gz")
  If BZip2.GZip(src, dst) Then 
    MsgBox("Compression succeeded!")
  Else
    MsgBox("Compression failed!")
  End If
```

This example opens an existing gzip file and decompresses it into a `MemoryBlock`:
```vbnet
  Dim f As FolderItem = GetOpenFolderItem("") ' the gzip file to open
  Dim data As MemoryBlock = BZip2.GUnZip(f)
  If data <> Nil Then
    MsgBox("Decompression succeeded!")
  Else
    MsgBox("Decompression failed!")
  End If
```

This example extracts a zip archive into a directory:
```vbnet
  Dim src As FolderItem = GetOpenFolderItem("") ' a zip file to extract
  Dim dst As FolderItem = SelectFolder() ' the destination directory
  Dim extracted() As FolderItem ' the list of extracted files/folders
  extracted = PKZip.ReadZip(src, dst)
```

This example performs an HTTP request that asks for compression, and decompresses the response:

```vbnet
  Dim h As New HTTPSocket
  h.SetRequestHeader("Accept-Encoding", "gzip, BZip2")
  Dim page As String = h.Get("http://www.example.com", 10)
  If h.PageHeaders.CommaSeparatedValues("Content-Encoding") = "gzip" Then
    page = BZip2.GUnZip(page)
  ElseIf h.PageHeaders.CommaSeparatedValues("Content-Encoding") = "BZip2" Then
    page = BZip2.Decompress(page) ' assume BZip2_ENCODING; some servers send RAW_ENCODING
  End If
```

This example performs a hand-rolled HTTP request using a TCPSocket, and demonstrates how the BZ2Stream can be used with any object that implements the `Readable` and/or `Writeable` interfaces:

```vbnet
  Static CRLF As String = EndOfLine.Windows
  Dim sock As New TCPSocket
  sock.Address = "www.example.com"
  sock.Port = 80
  sock.Connect()
  Do Until sock.IsConnected
    sock.Poll
  Loop Until sock.LastErrorCode <> 0
  sock.Write("GET / HTTP/1.0" + CRLF + "Accept-Encoding: gzip" + CRLF + "Connection: close" + CRLF + "Host: www.example.com" + CRLF + CRLF)
  Do
    sock.Poll
  Loop Until Not sock.IsConnected
  
  Dim headers As String = sock.Read(InStrB(sock.Lookahead, CRLF + CRLF) + 3)
  Dim z As BZip2.BZ2Stream = BZip2.BZ2Stream.Open(sock)
  Dim webpage As MemoryBlock = z.ReadAll ' read/decompress from the socket
  z.Close
```

## How to incorporate BZip2 into your Realbasic/Xojo project
### Import the `BZip2`, `USTAR`, and `PKZip` modules
1. Download the RB-BZip2 project either in [ZIP archive format](https://github.com/charonn0/RB-BZip2/archive/master.zip) or by cloning the repository with your Git client.
2. Open the RB-BZip2 project in REALstudio or Xojo. Open your project in a separate window.
3. Copy the `BZip2`, `USTAR`, and `PKZip` modules into your project and save.

### Ensure the BZip2 shared library is installed
BZip2 is installed by default on most Unix-like operating systems, including OS X and most Linux distributions, however at least BZip2 version 1.2.8 is needed.

Windows does not have it installed by default, you will need to ship the DLL with your application. You can use pre-built DLL available [here](http://BZip2.net/BZip2128-dll.zip) (Win32x86), or you can [build them yourself from source](http://BZip2.net/BZip2-1.2.8.tar.gz). 

RB-BZip2 will raise a PlatformNotSupportedException when used if all required DLLs/SOs/DyLibs are not available at runtime. 

The PKZip and USTAR modules may be used independently of the BZip2 module for reading and writing uncompressed archives. To do so set the `PKZip.USE_BZip2` and/or `USTAR.USE_BZip2` constants to `False`.