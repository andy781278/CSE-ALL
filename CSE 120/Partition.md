When we want multiple file systems on one disk, we can create partitions.

Each partition has an entire file system inside it
- super block, bitmaps, inodes data blocks...

Each partition can have different kinds of file systems and different OS

## Mounting
On Unix thought, it's different, they using mounting.

Mounting is the mechanism use to piece together multiple file systems into a single global name space.
- One files system is mounted as "/" (root)
- Other file systems attached at mount points
	- Empty directory in file system /home
	- Mounting the home file system attaches the root for home to /home in the name space
	- opening /home/user/file starts pathname translation in the root file system, continues in the home file system when crossing the mount point
- Mostly invisible to user and processes

