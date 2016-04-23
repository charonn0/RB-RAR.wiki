# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[Iterator](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator).Constructor

##Method Signature
```vbnet
Protected Sub Constructor(RARFile As FolderItem, Mode As Integer = UnRAR.RAR_OM_EXTRACT, Password As String = "")
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RARFile|FolderItem|A RAR archive|
|Mode|Integer|Optional. If specified, the operation mode|
|Password|String|Optional. If specified, the archive password|

##Notes
Prepares the iterator, but does not open the file itself.
