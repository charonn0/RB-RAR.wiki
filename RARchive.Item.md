# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[RARchive](https://github.com/charonn0/RB-RAR/wiki/RARchive).Item

##Method Signature
```vbnet
Function Item(Index As Integer) As UnRAR.RARItem
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The zero-based index of the archive entry to obtain metadata from|

##Return Value
A [RARItem](https://github.com/charonn0/RB-RAR/wiki/RARItem) representing the archive entry

##Notes
If the operation succeeds this method returns a `RARItem` containing the entry metadata. If this method returns `Nil` then refer to [RARchive](https://github.com/charonn0/RB-RAR/wiki/RARchive).[LastError](https://github.com/charonn0/RB-RAR/wiki/RARchive.LastError) for error details. 

This method raises an `OutOfBoundsException` if the archive did not contain an entry at the requested `Index`.
