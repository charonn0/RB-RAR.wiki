# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveEntry](https://github.com/charonn0/RB-RAR/wiki/UnRAR.ArchiveEntry).Operator_Compare

## Method Signature
```realbasic
Function Operator_Compare(OtherItem As UnRAR.ArchiveEntry) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherItem|ArchiveEntry|The ArchiveEntry to compare `Self` against. May be `Nil`.|


## Return Value
Returns `0` if `OtherItem` refers to the same archive and index as the current instance, otherwise non-zero.

## Notes
This is an operator overload method, which means that special calling syntax is used. To invoke the `Operator_Compare` method, use a comparison expression, e.g.:

```realbasic
    Dim rar As New UnRAR.Iterator(MyRarFile)
    If Not rar.MoveNext(UnRAR.RAR_TEST) Then MsgBox("Error")
    Dim r1 As UnRAR.ArchiveEntry = rar.CurrentItem
    If Not rar.MoveNext(UnRAR.RAR_TEST) Then MsgBox("Error")
    Dim r2 As UnRAR.ArchiveEntry = rar.CurrentItem
    If r1 = r2 Then ' invoke Operator_Compare
       MsgBox("Identical!")
    Else
       MsgBox("Different!")
    End If
```
