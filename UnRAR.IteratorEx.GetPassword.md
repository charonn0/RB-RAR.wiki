# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[IteratorEx](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx).GetPassword

## Event Signature
```realbasic
Event Function GetPassword(ByRef ArchivePassword As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ArchivePassword|String|Passed by reference, a String into which the archive password should be copied.|

## Return value
Return `True` to indicate that the password was stored in `ArchivePassword`. If you return `False` then the operation will be aborted.
