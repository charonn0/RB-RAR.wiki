# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveIterator](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator).Constructor

##Method Signature
```vbnet
Protected Sub Constructor(RARHandle As Integer, ArchFile As FolderItem, Mode As Integer, Password As String)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RARHandle|Integer|A handle to an open RAR archive|
|ArchFile|FolderItem|The archive file|
|Mode|Integer|The operation mode|
|Password|String|The archive password, if any|

##Notes
This Constructor method is protected. Use the [ArchiveIterator.Open](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Open) shared method to create a new instance.

##See also
[UnRAR.IterateArchive](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IterateArchive)
