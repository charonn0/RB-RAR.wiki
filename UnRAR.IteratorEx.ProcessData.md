# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[IteratorEx](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx).ProcessData

## Event Signature
```vbnet
Event Function ProcessData(NewData As MemoryBlock, Length As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|MemoryBlock|A read-only chunk of decompressed data|
|Length|Integer|The length, in bytes, of the `NewData`|

## Return value
Return `True` to abort the operation.

## Notes
This event will be raised whenever the processing mode specified to [MoveNext](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.MoveNext) is `RAR_EXTRACT` or `RAR_TEST`, but not `RAR_SKIP`. You can use this event in concert with `RAR_TEST` to extract directly into memory.
