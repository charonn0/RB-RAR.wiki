# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[IteratorEx](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx).Constructor

## Method Signature
```realbasic
Protected Sub Constructor(RARFile As FolderItem, Mode As Integer = UnRAR.RAR_OM_EXTRACT, Password As String = "")
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RARFile|FolderItem|A RAR archive|
|Mode|Integer|Optional. If specified, the open mode|
|Password|String|Optional. If specified, the archive password|

## Notes
Prepares the IteratorEx, but does not open the file itself.
