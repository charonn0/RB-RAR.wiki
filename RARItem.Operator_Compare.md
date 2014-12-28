# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[RARItem](https://github.com/charonn0/RB-RAR/wiki/RARItem).Operator_Compare

##Method Signature
```vbnet
Function Operator_Compare(OtherItem As RARItem) As Double
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherItem|RARItem|The RARItem to compare against. May be `Nil`.|


##Return Value
Returns `0` if `OtherItem` refers to the same archive and index as the current instance.

##Notes
This is an operator overload method, which means that special calling syntax is used. To invoke the `Operator_Compare` method, use a comparison expression, e.g.:

```vbnet
    Dim rar As New RARchive(MyRarFile)
    Dim r1 As RARItem = rar.Item(0)
    Dim r2 As RARItem = rar.Item(1)
    If r1 = r2 Then ' invoke Operator_Compare
       MsgBox("Identical!")
    Else
       MsgBox("Different!")
    End If
```
