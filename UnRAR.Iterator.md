# [UnRAR](https://github.com/charonn0/RB-RAR/wiki/UnRAR-Module).ArchiveIterator

##Class Declaration
```vbnet
Protected Class ArchiveIterator
```

##Notes
This class processes a RAR archive. To create a new instance pass the RAR archive as a `FolderItem` to the [Open](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Open) shared method. The archive is processed one entry at a time, from the first entry to the last. 

Create a new instance, and access the [CurrentItem](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.CurrentItem) method to read the headers of the current item in the archive.

Call the [ProcessItem](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.ProcessItem) method to process the current item and then advance the selection to the next item in the archive. `ProcessItem` will return `True` until an error occurs; note that this includes the end of the archive, so check [LastError](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.LastError) for details.

Only one instance can have a given archive open at any given moment.

##Methods
* [Close](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Close)
* [Constructor](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Constructor)
* [CurrentIndex](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.CurrentIndex)
* [CurrentItem](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.CurrentItem)
* [Destructor](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Destructor)
* [Handle](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Handle)
* [LastError](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.LastError)
* [ProcessItem](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.ProcessItem)
* [RARFile](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.RARFile)
* [Reset](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Reset)


##Shared Methods
* [Open](https://github.com/charonn0/RB-RAR/wiki/ArchiveIterator.Open)

##Example
```vbnet
  Dim archive As FolderItem ' assume a valid RAR archive
  Dim outputdir As FolderItem ' assume a valid directory
  Dim rar As UnRAR.ArchiveIterator = UnRAR.IterateArchive(archive)
  Do Until rar.LastError <> 0
    Call rar.ProcessItem(UnRAR.RAR_EXTRACT, outputdir)
  Loop
  rar.Close
```
##See also
* [UnRar.IterateArchive](https://github.com/charonn0/RB-RAR/wiki/UnRar.IterateArchive) method.