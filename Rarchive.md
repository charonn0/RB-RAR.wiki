This class represents a RAR archive. Pass the RAR as a FolderItem to the class constructor. To access
files inside the archive call the `ExtractItem` method.

To retreive metadata for a particular item, call the Item method. The `Item` method returns a [[RARItem]]
 for the archived file at the specified Index. To retreive metadata for all items use `ListItems` (which is much faster than calling `Item` in a loop.)

To test file(s), call `TestItem`.

Indices passed to Item, ExtractItem, and TestItem are zero-based: they run from 0 to RARchive.Count-1.
Pass -1 as the Index to operate on all items in the archive.

The `Comment` method returns the archive comment, if any.

You can have multiple instances of the RARchive class pointing to the same RAR file. However, only one
instance can have the archive open (for extraction, header reading, testing, or counting) at any given moment.

`ExtractItem` and `TestItem` will raise the `ProcessItem` event for **each** item in the archive, even if only a single item is being operated upon. If an item is being skipped, the `Operation` parameter to `ProcessItem` will be `RAR_SKIP`. Otherwise, the `Operation` will be either `RAR_EXTRACT` or `RAR_TEST`.

## Methods
     Function Comment() As String
Returns the archive comment, if any.

     Function Count() As Integer
Returns the number of items in the archive.

     Function ExtractItem(Index As Integer, SaveTo As FolderItem, Password As String = "") As Boolean
Extracts the item at `Index` to `SaveTo`. Pass `-1` and a directory to extract all items to the directory.

     Function Item(Index As Integer) As RARItem
Returns a RARItem for the archived item at `Index`

     Function LastError() As Integer
Returns the last UnRAR error code for the archive.

     Function ListItems() As RARItem()
Like `Item` but returns all items as an array.

     Function RARFile() As FolderItem
Returns the RAR archive file.

     Function TestItem(Index As Integer, Password As String = "") As Boolean
Tests the item at `Index`. Pass `-1` to test all items.
