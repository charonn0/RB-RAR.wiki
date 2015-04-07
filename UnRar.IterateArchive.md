# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).IterateArchive

##Method Signature
```vbnet
Protected Function IterateArchive(RARFile As FolderItem, Mode As Integer = RAR_OM_EXTRACT, Password As String = "") As UnRAR.ArchiveIterator
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RARFile|FolderItem|The RAR archive|
|Mode|Integer|The operation mode. By default `RAR_OM_EXTRACT`|
|Password|String|Optional. The archive password.|

##Return Value
An [ArchiveIteraror](https://github.com/charonn0/RB-RAR/wiki/ArchiveIteraror) object for processing the archive.

##Notes
A helper function that calls [ArchiveIterator.Open](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Open).
