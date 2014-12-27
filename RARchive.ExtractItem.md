# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[RARchive](https://github.com/charonn0/RB-RAR/wiki/RARchive).ExtractItem

##Method Signature
```vbnet
Function ExtractItem(Index As Integer, SaveTo As FolderItem, Password As String = "") As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The zero-based index of the archive entry to extract|
|SaveTo|FolderItem|The file or folder into which the entry should be extracted|
|Password|String|Optional. The archive password|

##Return Value
If the operation succeeds this method returns `True`. If this method returns `False` then the operation failed; refer to [RARchive](https://github.com/charonn0/RB-RAR/wiki/RARchive).[LastError](https://github.com/charonn0/RB-RAR/wiki/RARchive.LastError) for error details.

##Notes
Extracts the archive entry at `Index` to the file/folder pointed to with `SaveTo`. If an archive password is required, pass it as `Password`.
