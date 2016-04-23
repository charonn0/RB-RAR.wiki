# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[Iterator](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator).CurrentItem

##Method Signature
```vbnet
Function CurrentItem() As UnRAR.ArchiveEntry
```
##Return value
An [ArchiveEntry](https://github.com/charonn0/RB-RAR/wiki/UnRAR.ArchiveEntry) representing the RAR entry at the current archive index.

##Notes
The returned ArchiveEntry contains information about the entry at the current index. Call [MoveNext](https://github.com/charonn0/RB-RAR/wiki/Iterator.MoveNext) to process the current item and advance the current index by one.

##See also
[Iterator.CurrentIndex](https://github.com/charonn0/RB-RAR/wiki/Iterator.CurrentIndex)
