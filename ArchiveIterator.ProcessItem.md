# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveIterator](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator).ProcessItem

##Method Signature
```vbnet
Function ProcessItem(ProcessingMode As Integer, ExtractPath As FolderItem = Nil) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|ProcessingMode|Integer|The action to take when processing the current item (`RAR_EXTRACT`, `RAR_SKIP`, or `RAR_Test`)|
|ExtractPath|FolderItem|Optional. The target file or folder into which the item should be extracted.|

##Return Value
Returns `True` until an error occurs; note that this includes the normal end of the archive, so check [LastError](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.LastError) for details.

##Notes
Pass a directory to extract the item using it's original name and folder hierarchy (relative to the passed directory.) Pass a file to extract directly into the file. Pass `Nil` if the operation does not need an extraction target (i.e. `RAR_SKIP` or `RAR_TEST`) or to extract into the current working directory of your application using the original name.
