# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveIterator](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator).Open

##Method Signature
```vbnet
Shared Function Open(RARFile As FolderItem, Mode As Integer, Password As String) As UnRAR.ArchiveIterator
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RARFile|FolderItem|The RAR archive|
|Mode|Integer|The operation mode|
|Password|String|The archive password, if any|

##Return value
Returns an instance of `ArchiveIterator` using the archive file, mode, and password.

##See also
* [UnRAR.IterateArchive](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IterateArchive)
* [ArchiveIterator.Constructor](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Constructor)
* [ArchiveIterator.Close](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Close)
