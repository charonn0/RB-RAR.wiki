# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[IteratorEx](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx).VolumeChanged

## Event Signature
```realbasic
Event Function VolumeChanged(VolumeNumber As Integer, NewVolume As FolderItem) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|VolumeNumber|Integer|The volume number of the new volume|
|NewVolume|FolderItem|The path to the New volume|

## Return value
Return `True` to abort the operation.

## Notes
This event indicates that UnRAR successfully changed to the volume indicated by the parameters.

## See also
[IteratorEx.ChangeVolume](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.ChangeVolume)
