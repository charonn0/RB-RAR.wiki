# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).IsRARArchive

## Method Signature
```realbasic
Function IsRARArchive(Extends Arch As FolderItem) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Arch|FolderItem|The RAR archive|

## Return Value
Returns `True` if the file is likely a RAR archive.

## Notes
This method [extends](http://docs.xojo.com/index.php/Extends) the FolderItem class. It detects both plain RAR archives and RAR self-extracting archives (a RAR archive appended to stub executable.)