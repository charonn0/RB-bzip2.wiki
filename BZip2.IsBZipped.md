# [BZip2](https://github.com/charonn0/RB-BZip2/wiki/BZip2).IsBZipped

## Method Signatures
```realbasic
 Function IsBZipped(Extends TargetFile As FolderItem) As Boolean
 Function IsBZipped(Extends Target As MemoryBlock) As Boolean
```

## Parameters
### `IsBZipped(FolderItem) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|TargetFile|FolderItem|The file to examine|

### `IsBZipped(MemoryBlock) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|Target|MemoryBlock|The memory to examine|

## Return value
Returns `True` if the file/memory is likely compressed with BZip2.
