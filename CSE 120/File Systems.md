- Implements an abstraction (files) for secondary storage
- Organize files logically (directories)
- permit sharing of data among processes, people, and machines
- protect data from unwanted access (protection)

OSes abstract file systems behind an interface
- Unix: virtual file system (VFS)
- Windows: installable file system (IFS)

interface defines set of methods and data types
- OS implemented to use any file system through this interface
- Linux (ext3 ext4 xfs btrfs), windows (FAT16 FAT32 NTFS)

## Files
- A file is a data with some properties
	- Contents, size, owner, last read/write time, protection
- A file also have a type
	- Understood by the file system
		- Block, character, device, portal, link
	- Understood by other parts of the OS or runtime libraries
		- Executable, dll, source, object, text
- A file's type can be encoded in its name of contents
	- Windows encodes type in name
		- .exe, .zip, .rar, .dll, .jpg
	- Unix encodes type in contents
		- magic numbers, initial characters,  #! for shell scripts

## Directories
- Two purpose
	- for users, they provide a structured way to organize files
	- for file system, they provide a convenient naming interface that allows the implementation to separate logical file organization from physical file placement on the disk
- Supports multi-level directories
- OSes support the notion of a current directory
	- relative names in respect to current directory
	- abs name start from root of dir tree
	- maintained on a per-process basis

Internals
- a directory is a list of entries
	- <name, location>
	- name is just name of file or dir
	- location depends on how the file is represented on disk
- List is unordered, effectively random
	- Entries sorted by program that reads the directory
- Directories typically stored in files
	- only need to manage one kid of secondary storage unit

Path name translation
- Open directory /
- search for one, get location of one in dir entry
- repeat until you get to the end

OS spend a lot of time walking directory paths
- this is why open is separate from read and write
- OS will cache prefix lookups for performance


## File Sharing
File sharing has been around since time sharing, easy to do on a single machine, networks gives us remote sharing
- Important for getting work done, basis for communication and synchronization
- two key issues
	- semantics of concurrent access (we learned stuff about it)
	- Protection


## File Buffer Cache
Apps exhibit significant locality for reading and writing files. Cache file blocks in memory to capture locality
- cache is system wide, used and shared by all processes
- reading from cache makes a disk perform like memory
- even a small cache can be very effective

Issue
- competes with VM
- has limited size
- need replacement algorithm (form of LRU)

Caching writes
- OS typically do write back caching
	- maintain a queue of uncommitted blocks
	- periodically flush the queue to disk (30 second)
	- if blocks changed many times in 30 seconds, only need one I/O
	- If blocks deleted before 30 seconds, no I/O needed
- Unreliable but practical
	- On a crash, all writes within the last 30s are lost
	- Modern OSes do this by default, too slow otherwise
	- Sys calls enables apps to force data to disk

## File System Layout
File System Blocks
- File systems define a block size (4KB)
	- disk space is allocated in granularity of blocks
	- independent of physical sector size

Files span multiple disk blocks
- 2MB file uses $2*1024*1024/4096 = 512$ blocks
- files smaller than 1 block uses 1 minimum block
- internal fragmentation

#### Contiguous Layout
We keep track of a pointer to the start of a list of blocks in a row for the file. We put them in one after another. But now we have an issue of having gaps when some files are freed, but all the small freed gaps are too small for one big gap for a bigger file.
#### Linked Layout
Instead of a continuous list, we keep a linkedlist that can jump between gaps, each block links to the one after and one before. But random access is costly
#### Indexed Layout
Make special block called index block to store pointers to data blocks. Directory entry points to the index block. This solves the fragmentation problem and fills gaps, and it also solves random access problem. Basically, make a separate block that links to all of the blocks for the file. Every file has 1 index block.

## File Metadata
Unix inodes are special index blocks that also store metadata for a file
- File size, user and group of file owner, protection bits, reference count, timestamps

![[Pasted image 20261201182058.png]]
If the index block is not big enough, there can be indirect blocks that each lead to another block of addresses, we can layer this.

## Superblock
stores metadata information about the whole file system. It determines the location of root directory. Always a well known disk location, often replicated across the disk for reliability.
![[Pasted image 20261201182311.png]]
The superblock stores a pointer to the root directory for the entire file system.
It is the basis for translating all path names. It is at a fixed, pre-determined location on disk.

## Block Allocation
The File System needs to know which blocks are free and which are allocated. Free map blocks stores a bitmap, one bit per block. Setting a bit means the block is allocated.

![[Pasted image 20261201182626.png]]

> [!warning] Unix Inodes != Directories
> Directories are files, so inodes also describe where the blocks for directories are placed on the disk, each directory and file has its own inode

## Path Name Translation
Directory entries map file names to inodes
- To open /one, use superblock to find inode for / on disk
- open / and look for entry for one
- this entry gives disk block number for the inode for one
- read inode for one into memory
- the inode says where first data block is on disk
- read that into memory to access the data in the file

## Alias
Two pointers that point to the same file.

### Soft Links
Soft links are symbolic links, they create aliases via path name translation. It start when hitting a softlink. Implemented by storing the alias as a string in a file and flagging the inode as a soft link. When the FS reads the path alias from the file, it restarts translation

### Hard Links
Aliases via inode pointers in directory entries instead of within the file. A directory entry maps a name to an inode. Creating a hard link adds another directory entry mapping the new name to the same inode as the old name. It adds a new pointers, link, to the inode. Reference count in the inode also incremented. The . and .. names are hard link to directories.


## Create
Allocate an inode
- Initialize the metadata, update inode bitmap
Allocate a directory entry in the directory for the file, each entry maps new to the inode allocated for new
When process starts writing to the file, allocate data blocks
- Update inode to point to data blocks allocated
- update data block bitmap
- continue to allocate e data blocks on demand

## Rename
It creates a new directory entry with the new name that points or links to the same inode as the old, then it deletes the entry directory for the old name. Only directories are modified, file and inodes stay the same.

## Delete
Remove the directory entry for the name being deleted. Decrement the reference count in the inode. If the file still has links to it, nothing else happens.
- If there are no more remaining links, free up the data blocks and inodes. Block data is not erased.
- If the file is still open in any process, the directory entry is removed by the file blocks are not until the last process with the file open closes it.