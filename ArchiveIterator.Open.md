# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[Iterator](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator).Open

##Method Signature
```vbnet
Shared Function Open(RARFile As FolderItem, Mode As Integer, Password As String) As UnRAR.Iterator
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RARFile|FolderItem|The RAR archive|
|Mode|Integer|The operation mode|
|Password|String|The archive password, if any|

##Return value
Returns an instance of `Iterator` using the archive file, mode, and password.

##See also
* [UnRAR.IterateArchive](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IterateArchive)
* [Iterator.Constructor](https://github.com/charonn0/RB-RAR/wiki/Iterator.Constructor)
* [Iterator.Close](https://github.com/charonn0/RB-RAR/wiki/Iterator.Close)
