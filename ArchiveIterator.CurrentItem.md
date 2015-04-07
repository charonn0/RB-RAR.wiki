# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).[ArchiveIterator](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator).CurrentItem

##Method Signature
```vbnet
Function CurrentItem() As UnRAR.RARItem
```
##Return value
A RARItem representing the RAR entry at the current archive index.

##Notes
The returned RARItem contains information about the entry at the current index. Call [ProcessItem](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.ProcessItem) to process the current item and advance the current index by one.

##See also
[ArchiveIterator.CurrentIndex](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.CurrentIndex)
