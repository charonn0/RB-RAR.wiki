# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveEntry](https://github.com/charonn0/RB-RAR/wiki/UnRAR.ArchiveEntry).Constructor

## Method Signatures
```realbasic
Sub Constructor(Data As RARHeaderData, Index As Integer, RAR As FolderItem)
Sub Constructor(Data As RARHeaderDataEx, Index As Integer, RAR As FolderItem)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|RARHeaderData(Ex)|A raw UnRAR data structure|
|Index|Integer|The index of the entry in the archive to which the structure refers|
|RAR|FolderItem|The file containing the archive|

## Notes
Pass the data structure, the index of the item, and the original archive file.
