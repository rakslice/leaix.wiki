([Moved.](https://codeberg.org/rakslice/leaix/wiki/AIX-PS-2-xhd) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

This is going to be a little terse but a lot better than nothing for posterity.

## What is xhd?

Basically xhd is a system included in AIX 1.x so that multiple unrelated disk drivers in the system can share a single device major number (actually two major numbers: one for major number for accessing whole disks and AIX slices and another major number for accessing real MBR partitions, but a single *set* of device major numbers for use across all drives), and within those majors share the device minor number space dynamically, so that for instance you can move all your drives from one brand disk controller to another that both need different drivers and you can keep all the drivers in the kernel at once and have it just work (or rather to at least allow the remote possibility of it just working if everything happens to get the same drive numbers with the new arrangement), without having to solve a chicken and egg problem of rebuliding the kernel or changing the disk device nodes in advance of the hardware changeover and drivers you can use them with not being testable yet.  Also this scheme makes a few tiny improvements to the available driver callbacks, with a bit more common code.

## How is it used / how does it work?

xhd has its own driver with its own routines provided to the os, and it makes all xhd-controlled disk devices available and accepts all calls about them, and its routines basically just hand off calls to the routines of the appropriate registered driver based on the drive number. These individual xhd-using drivers also exist as normal drivers with a major number, but they expose only a *dd*`init()` and their own major is not normally used for any devices. They do not register routines for other functionality the usual way, but they provide them by registering callbacks with xhd within their `init()` as follows.

The most of the basics of the xhd interface are defined in the aix headers' `xhd.h`. Each driver that uses it provides a static `struct xhd_link` instance for xhd, and in its *dd*`init()` it populates that struct with defaults, pointers to its various driver callback functions, and some other metadata, including flags `INITIALIZED` and `PRESENT` but not `DRIVES_VALID` yet, and calls `xhd_register_dd()` on it.

Example from `atahdinit()`:

https://github.com/rakslice/ide/blob/336577b37a9d97b785a0729bdac5f011c784619f/ide_aix.c#L306

```
        ata_xhd_link.next = NULL;
        ata_xhd_link.drive_offset = 0;
        ata_xhd_link.driver_name = "atahd";
        ata_xhd_link.min_drives = 0;
        ata_xhd_link.max_drives = ATA_MAX_CTRL * ATA_MAX_DRIVES;
        ata_xhd_link.flags = XHDL_INITIALIZED | XHDL_PRESENT;
        ata_xhd_link.init = (int(*)())atahdinit;
        ata_xhd_link.open = (int(*)())wrapped_ataopen;
        ata_xhd_link.close = (int(*)())wrapped_ataclose;
        ata_xhd_link.read = ataread;
        ata_xhd_link.write = atawrite;
        ata_xhd_link.ioctl = (int(*)())wrapped_ataioctl;
        ata_xhd_link.park = (int(*)())atahdpark;
        ata_xhd_link.dump = atadump;
        ata_xhd_link.strategy = atastrategy;
        ata_xhd_link.mbstrategy = (int(*)())ata_mbstrategy_trivial;
        ata_xhd_link.get_partition = (int(*)()) atahd_get_partition;

        xhd_register_dd(&ata_xhd_link);
```

The other bits of the interface are just an extern array to get the xhd major numbers, and a helper function `hdinitpart()` for reading the partition and vtoc info.


From experimental ide driver:

https://github.com/rakslice/ide/blob/336577b37a9d97b785a0729bdac5f011c784619f/ide_aix.c#L87

```
/* xhd interface */
extern int xhd_register_dd(struct xhd_link * xhl);
extern int xhdmajor[2];
extern int hdinitpart(dev_t xhd_dev, dev_t mxhd_dev, caddr_t read_buf, struct hdpart * hdpart_array, int vtocflg[2][2]);
```

(For the basics of where the vtocs are at and what they refer to see [[AIX PS 2 minidisks   slices]])

The tl;dr of then how the minor device number space is used is that the high 11 bits are used as the xhd drive number, your individual xhd-using driver gets some number of drive entries it asks for as a contiguous range within that and xhd figures out what offset to put that range at within that number space when the drivers are being initialized. And then the low 5 bits are there for use for per-drive device purposes (slices, partitions etc.)
https://github.com/rakslice/ide/blob/aix_ps2_test_merge/ide.h#L202

From this point all the driver's calls go to it through xhd -- its ordinary major is not used and it doesn't register any callbacks through the ordinary device registration calls.

## What majors does xhd normally use?

Typically xhd's own major, which is the one used for slices, is `3`, and the secondary one ("an alternate major device for minidisk drivers that addresses the disk as dos partitions"), which goes into `/etc/master` as `mxhd`, is `14`.