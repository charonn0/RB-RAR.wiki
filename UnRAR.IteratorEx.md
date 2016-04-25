# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).IteratorEx

##Class Declaration
```vbnet
Public Class IteratorEx
Inherits UnRAR.Iterator
```

##Notes
This class processes a RAR archive just like the Iterator class, but with additional features such as UTF-16 file names, reading encrypted headers, in-memory decompression, and more robust multi-volume archives. To create a new instance pass the RAR archive as a `FolderItem` to the [Constructor](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.Constructor) method. The archive is processed one entry at a time, from the first entry to the last. 

Create a new instance, and access the [CurrentItem](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.CurrentItem) method to read the headers of the current item in the archive.

Call the [MoveNext](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.MoveNext) method to process the current item and then advance the selection to the next item in the archive. `MoveNext` will return `True` until an error occurs; note that this includes the end of the archive, so check [LastError](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.LastError) for details.

Only one instance can have a given archive open at any given moment.

##Event definitions
* [ChangeVolume](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.ChangeVolume)
* [GetPassword](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.GetPassword)
* [ProcessData](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.ProcessData)
* [VolumeChanged](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.VolumeChanged)

##Methods
* [ArchiveFile](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.ArchiveFile)
* [Close](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.Close)
* [Constructor](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.Constructor)
* [CurrentIndex](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.CurrentIndex)
* [CurrentItem](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.CurrentItem)
* [Destructor](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.Destructor)
* [Handle](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.Handle)
* [LastError](https://github.com/charonn0/RB-RAR/wiki/UnRAR.Iterator.LastError)
* [MoveNext](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.MoveNext)
* [Reset](https://github.com/charonn0/RB-RAR/wiki/UnRAR.IteratorEx.Reset)


##Example
```vbnet
  Dim archive As FolderItem ' assume a valid RAR archive
  Dim outputdir As FolderItem ' assume a valid directory
  Dim rar As New UnRAR.IteratorEx(archive)
  Do Until Not rar.MoveNext(UnRAR.RAR_EXTRACT, outputdir)
    App.YieldToNextThread
  Loop
  rar.Close
```
##See also
* [UnRAR.Iterator](https://github.com/charonn0/RB-RAR/wiki/UnRar.Iterator) class.