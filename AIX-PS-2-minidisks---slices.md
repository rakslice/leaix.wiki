([Moved.](https://codeberg.org/rakslice/leaix/wiki/AIX-PS-2-minidisks-slices) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

AIX, like other unixes of this era, uses its own sub-partition slices for individual filesystems within a smaller number of PC-style MBR partitions; AIX calls the slices "minidisks".

The record(s) with the details of the slices are called the vtoc (a generic term, which stands for Volume Table of Contents).

So the typical question about disk driver implementation for these is:  What is the format of the vtoc and where is it stored? Beyond the [Technical Reference](http://ps-2.kev009.com/aixps2/boo2pdf/SC23-2300-01_AIX_PS2_and_System370_Technical_Reference_Mar_1991.pdf), there is a wealth of information you can get out of the headers, in particular see `minidisk.h` and `mdisk.h`.

A quick summary:

There is an MBR partition of type AIX Boot (id 8), which immediately at the first sector of the partition has 7 sectors of fixed-offset stuff: 1 spare sector (I think this is just for alignment with the MBR sector in the temp buffer) followed by a 3 sector vtoc and then a 3 sector identical backup copy of the vtoc.  Each sector of the 3-byte vtoc has a sequence number which must match the other sectors. Also the 2-byte words of the vtoc are checksummed and compared with the checksum at the end of the 3rd sector. And the primary and backup copies of the vtoc's checksums must also match each other.  All of the actual record fields with the minidisk sector ranges are in the first sector of the vtoc; the other two sectors are mostly string table for mount point names.

The slices are defined with the `block_s` start and `length` fields in the records in terms of 512 byte sectors presumably for easy convertibility with also sector-based partition table boundaries.

For the vtoc to validate, the minidisks must not cross the boundaries of partitions other than those of types AIX Boot (id 8) and AIX Non-boot (id 9).

AIX PS/2 uses 4096-byte logical blocks, which is why there's room for 7 sectors before a potential superblock immediately after block 0, and foreshadowing: this 4096-byte block logical address is the interface that the disk drivers provide to the OS with e.g. `bread`.

Each minidisk has a type code; there are dedicated swap and dump and effectively pipe and bad block minidisk types, and other normal filesystem type minidisks all share the same type. The root disk is distinguished by its mount point string "/".

To document:
- The minor number allocation for standalone drivers
- There's furthermore a whole combined scsi mess but I probably won't go into it