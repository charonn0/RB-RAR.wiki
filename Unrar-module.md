The UnRar module contains declares, constants, structures, and other items related to using unrar.dll.

## Methods

    Protected Function FormatError(RARErrorNumber As Integer) As String
This method returns an error message for a given RAR error number

    Protected Function IsAvailable() As Boolean
Returns `True` if unrar.dll is available.

    Function IsRARArchive(Extends Arch As FolderItem) As Boolean
Returns `True` if the passed folderitem is (probably) a RAR archive.

    Protected Function Version() As Integer
Returns the DLLVersion of unrar.dll

## External Methods (declares)

    Protected Soft Declare Function RARCloseArchive Lib "UnRAR" (Handle As Integer) As Integer
Closes a RAR handle previously obtained from `RAROpenArchive`

    Protected Soft Declare Function RARGetDllVersion Lib "UnRAR" () As Integer
Returns the DLL version.

    Protected Soft Declare Function RAROpenArchive Lib "UnRAR" (ByRef Data As RAROpenArchiveData) As Integer
Opens the RAR file specified in the `RAROpenArchiveData` structure. Populates the structure and returns a RARHandle.

    Protected Soft Declare Function RARProcessFile Lib "UnRAR" (Handle As Integer, Operation As Integer, Desintation As CString, DestName As CString) As Integer
Performs the `Operation` on the current item and moves the current position in the archive to the next item. `Destination` and `DestName` are used only for extraction; `Destination` is the path to the directory in which to extract the item, `DestName` specifies the absolute path of the file to extract to.

    Protected Soft Declare Function RARReadHeader Lib "UnRAR" (Handle As Integer, ByRef HeaderData As RARHeaderData) As Integer
Reads the RAR header structure for the current item. Returns `0` on success or a RAR error code on error.

    Protected Soft Declare Sub RARSetPassword Lib "UnRAR" (Handle As Integer, Password As CString)
Sets the encryption password for a RAR handle.

## Constants
    Const ArchiveFlag_AuthenticityInfo = &h020
    Const ArchiveFlag_Comment = &h002
    Const ArchiveFlag_EncryptedNames = &h080
    Const ArchiveFlag_FirstVolume = &h100
    Const ArchiveFlag_Locked = &h004
    Const ArchiveFlag_NewNamingScheme = &h010
    Const ArchiveFlag_RecoveryRecord = &h040
    Const ArchiveFlag_Solid = &h008
    Const ArchiveFlag_Volume = &h001
    Const ErrorBadArchive = 13
    Const ErrorBadData = 12
    Const ErrorEClose = 17
    Const ErrorECreate = 16
    Const ErrorEndArchive = 10
    Const ErrorEOpen = 15
    Const ErrorERead = 18
    Const ErrorEWrite = 19
    Const ErrorNeedPassword = 255
    Const ErrorNoMemory = 11
    Const ErrorSmallBuff = 20
    Const ErrorUnknown = 21
    Const ErrorUnknownFormat = 14
    Const ItemFlag_CommentPresent = &h08
    Const ItemFlag_ContinuedNext = &h02
    Const ItemFlag_ContinuedPrev = &h01
    Const ItemFlag_Directory = &h20
    Const ItemFlag_Encrypted = &h04
    Const ItemFlag_Solid = &h10
    Const RAR_DLL_VERSION = 3
    Const RAR_EXTRACT = 2
    Const RAR_OM_EXTRACT = 1
    Const RAR_OM_LIST = 0
    Const RAR_SKIP = 0
    Const RAR_TEST = 1
    Const RAR_VOL_ASK = 0
    Const RAR_VOL_NOTIFY = 1
    Const UCM_CHANGEVOLUME = 0
    Const UCM_NEEDPASSWORD = 2
    Const UCM_PROCESSDATA = 1

## Structures

    Structure RARHeaderData
	    ArchiveName As String*260
	    FileName As String*260
	    Flags As UInt32
	    PackedSize As UInt32
	    UnpackedSize As UInt32
	    HostOS As UInt32
	    FileCRC As UInt32
	    FileTime As UInt16
	    FileDate As UInt16
	    UnpVer As UInt32
	    Method As UInt32
	    FileAttr As UInt32
	    CommentBuffer As Ptr
	    CommentBufferSize As UInt32
	    CommentSize As UInt32
	    CommentState As UInt32
    End Structure

    Structure RAROpenArchiveData
	    AchiveName As Ptr
	    OpenMode As UInt32
	    OpenResult As UInt32
	    Comments As Ptr
	    CommentBufferSize As UInt32
	    CommentSize As UInt32
	    CommentState As UInt32
    End Structure

## Enumerations

    Enum PackingMethods
		Store=&h30
		Fastest=&h31
		Fast=&h32
		Normal=&h33
		Good=&h34
		Best=&h35
	End Enum