Disks are messy physical devices

Since it's physical, its slow and has a lot of errors, unlike SSDs which are transistors

OS's job is to hide this mess from higher level software and provide different levels of disk access.

![[Pasted image 20261201163313.png]]

specifying disk requests requires a lof of info
- cylinder #, surface #, track #, sector #, transfer size...
- older disks asks for all of this, and OS needs to know all disk parameters

Modern disks are more complicated
- not all tracks are the same size, sectors are remapped...

Current disks provide a higher level interface
- The disk exports data as a logical array of blocks
- disk maps logical blocks to exact sector
- only need to specify logical block # to read/write
- but then disk parameters are hidden from OS

Disk performance
- Seek - moving disk arm to correct cylinder/track
- rotation - waiting for sector to rotate under the head
- transfer - transfer data from surface to disk controller
Try to minimize all 3

## Solid State Drive (SSD)
Most common in personal devices, small and no physical moving parts, harder than hard disks
File system remain unchanged
- Initially still use SATA
- but overtime moved to PCIe M.2/3
	- much higher performance

## Non-Volatile Memory (NVM)
New technology that also provides non-volatile memory. Performance close to DRAM, but persistent
- Byte addressable
- unlike SSD, NVM will have a dramatic effect on both OS and applications
- Intel/Micron Optane first commercially available product
	- canceled

