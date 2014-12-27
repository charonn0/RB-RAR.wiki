# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).RARchive

##Class Declaration
```vbnet
Global Class UnRAR.RARchive
```

##Notes
This class represents a RAR archive. Pass the RAR as a FolderItem to the class constructor. To access
files inside the archive call the [`ExtractItem`](https://github.com/charonn0/RB-RAR/wiki/RARchive.ExtractItem) method.

To retrieve metadata for a particular item, call the Item method. The [`Item`](https://github.com/charonn0/RB-RAR/wiki/RARchive.Item) method returns a [RARItem](https://github.com/charonn0/RB-RAR/wiki/RARItem) for the archived file at the specified Index. To retrieve metadata for all items use [`ListItems`](https://github.com/charonn0/RB-RAR/wiki/RARchive.ListItems) (which is much faster than calling `Item` in a loop.)

To test file(s), call [`TestItem`](https://github.com/charonn0/RB-RAR/wiki/RARchive.TestItem)

Indices passed to `Item`, `ExtractItem`, and `TestItem` are zero-based: they run from 0 to [`RARchive.Count`](https://github.com/charonn0/RB-RAR/wiki/RARchive.Count)-1. Pass `-1` as the Index to operate on all items in the archive.

The [`Comment`](https://github.com/charonn0/RB-RAR/wiki/RARchive.Comment) method returns the archive comment, if any.

You can have multiple instances of the `RARchive` class pointing to the same RAR file. However, only one
instance can have the archive open (for extraction, header reading, testing, or counting) at any given moment.

`ExtractItem` and `TestItem` will raise the `ProcessItem` event for **each** item in the archive, even if only a single item is being operated upon. If an item is being skipped, the `Operation` parameter to `ProcessItem` will be `RAR_SKIP`. Otherwise, the `Operation` will be either `RAR_EXTRACT` or `RAR_TEST`.

##Methods
* [Comment](https://github.com/charonn0/RB-RAR/wiki/RARchive.Comment)
* [Constructor](https://github.com/charonn0/RB-RAR/wiki/RARchive.Constructor)
* [Count](https://github.com/charonn0/RB-RAR/wiki/RARchive.Count)
* [ExtractItem](https://github.com/charonn0/RB-RAR/wiki/RARchive.ExtractItem)
* [Item](https://github.com/charonn0/RB-RAR/wiki/RARchive.Item)
* [LastError](https://github.com/charonn0/RB-RAR/wiki/RARchive.LastError)
* [ListItems](https://github.com/charonn0/RB-RAR/wiki/RARchive.ListItems)
* [RARFile](https://github.com/charonn0/RB-RAR/wiki/RARchive.RARFile)
* [TestItem](https://github.com/charonn0/RB-RAR/wiki/RARchive.TestItem)

##Event Definitions
* [OperationProgress](https://github.com/charonn0/RB-RAR/wiki/RARchive.OperationProgress)
