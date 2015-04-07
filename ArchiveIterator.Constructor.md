# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveIteraror](https://github.com/charonn0/RB-RAR/wiki/ArchiveIteraror).Constructor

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
This Constructor method is protected. Use the [ArchiveIteraror.Open](https://github.com/charonn0/RB-RAR/wiki/ArchiveIteraror.Open) shared method to create a new instance.

##See also
[UnRAR.IterateArchive](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IterateArchive)
