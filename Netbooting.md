([Moved.](https://codeberg.org/rakslice/leaix/wiki/Netbooting) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

The [network installation support added in PTF0024](https://www.sun1.sunhelp.org/other-non-sun/old-UNIX-etc/AIX%201.3%20for%20PS2/AIX%201.3%20Docs/AIX_PTF0024_U436295.html#SPE-U400005) is not netbooting, it's just a 4-floppy based install that loads the rest of base and software disk set content from nfs, to install to a local hard drive.

On the plus side this means you can configure TCP actually interactively and there's no esoteric network servers needed other than an nfs version 3 or earlier server. On the minus side the idea of a diskless workstation remains elusive.

But what would it take to get from here to actually booting off the network?

## For background:

For the basic possibility of building boot floppies that work like the originals but with a rebuilt kernel see [[How to create a custom boot disk for network installation with PTF0024]]

The basic choices of the floppies version of the boot menu are:
- Boot from Diskette/Boot from Hard Disk - what disk's fs the kernel will be loaded from, the boot floppies or the hd
- Run system from hard disk yes/no - whether to use a root fs on the hd or a root floppy (e.g. install floppy or maintenance floppy)
- single user / multi user - which is to either prompt during the kernel startup whether to start in single user, where you have to further say y for single user, or to just not prompt and boot straight into multi (if other criteria like the disk checks pass)

The basic outline of the aix install phases no matter what the install source is:
1) boot from the boot floppies with "run system on hard disk" no, which prompts for a root disk, and you put in the install disk. here you choose a layout for the the minidisks and it partitions and sets up a minimal root filesystem on the hd with stuff copied from the install floppy root
2) boot from the boot floppies with "run system on hard disk" yes, which boots using the minimal root file system on the hd and prompts you for another source to install the base os from, and sets up the base os including a stock kernel and bootloader
3) (for ptf0024 update) boot from the floppies again as we don't have a compatible kernel and loader yet, with "run system on hard disk" yes and leave it on single user mode, and answer y. run `updatep -ac` and install the U436295 update (the part of ptf0024 that covers the loader and kernel)
4) at this point I apply the y2k patch, which can be done the same boot as the applying the U436295 update if applicable, which means I halt and power off afterwards if it's a vm so the time gets reset from the host
5) boot from the hd, and there's some first time setup that does an additional reboot
6) install other disk sets

The 4 floppies for a network install are:
- The 2 boot floppies, which contain the kernel and other standalone tools -- which have a filesystem that is mostly on the first disk and with just the kernel (`unix`) continuing onto the second disk
- The install disk which contains the root filesystem (i.e. a root disk) to use during the first part of the install (minidisk creation)
- The netmagic disk used in the second part of the install (base os installation) when doing a network install, which is just another floppy with a filesystem with more files needed for setting up tcp and mounting the nfs mount

The infrastructure of the floppy-based boot is:
- The x86 real mode boot sector/pre-filesystem code on the first boot floppy, uses bios int13h disk access
- The text mode menu and bootloader, which is real mode code that comes from from the raw binary file `boot` on the boot disks' filesystem; when booting this loads the requested kernel from the fs, prompting to switch floppies as needed, and then prompts you to put in the root disk but doesn't read it yet (so notably there is no sanity check you still have boot disk in) and switches to protected mode and launches the kernel.  i.e. everything in regular vga text mode, with white text, is this. uses bios int13h disk access 
- The kernel `unix.gen` on the boot floppies which has the pipedev/rootdev/swapdev pointed at the floppy dev, so that when it gets jumped to with a rootdisk floppy already inserted everything is ready to work. If you choose to "run system on hard disk" the menu system overrides those settings back to the normal slices for them on the hd. The part of the install that happens in the kernel is the green text part.
- The install root floppy has the regular binary `/etc/maint`, which is responsible for all the parts of the installation up to the base os that happen with the kernel running; this is launched with `/etc/maint -c` in the root floppy's `/generic/inittab` which then all get copied onto the minimal root from here for the second phase. Normally `/etc/maint -c` is the second phase part starting with choosing an installation source, and `/etc/maint` with no param is the first phase where you set up minidisks that we want on the install floppy, but there is an internal check in `/etc/maint` that overrides the effect of `-c` if the root disk is a floppy and then having the one with `-c` there get copied to the minimal root does the right thing on the second phase

I don't know what there is in the way of actual diskless workstation support (that is to say, automatic configuration of tcp and automatic mounting of an nfs root) in the kernel -- the bulk of the pieces can be there, like the enabled tcp stack and nfs support , it's just a matter of whether anything there can configure them.  This tcp stack is very bsd like and potentially an off the shelf commercial source offering for sysv, and the nfs support is probably source straight from sun

## To the order of the day

How can we improvise a better netboot without trying to solve having an actual nfs root and just improving/adapting these existing phases?
- We can get a packer working on the already-prepared kernel to vastly reduce its size (by compression, and also by dumping sections only necessary for prep and debugging)
- Along with that we can take off the other standalone utils which aren't needed for kernel booting
- If we make the boot floppies filesystem small enough this way it gets rid of the boot floppy swap
- If we can use a ramdisk rootfs we can avoid the need for a separate floppy root disk -- on a vm just another inconvenient disk swap; on a real system a floppy root is very slow, but also kernel floppy access requires a real legacy floppy drive and all the other floppy access uses int13 which will work with various sorts of bios emulated floppies like usb floppies, potentially other usb disk devices, and presumably el torito floppy emulation with an image on cd-rom, and syslinux' memdisk which can be netbooted as pxelinux
- With a ramdisk we can potentially make the rootfs arbitrarily larger than a single floppy, potentially combining the root and netboot disks, getting rid of the third disk swap

## So, some to-do lists.

Actual things we need that apply to both a full running system from ramdisk + nfs and a diskless installation:
```
x ramdisk driver
x ability for the ramdisk driver to use a built in image
x patchdeck settings to use the root device from ramdisk)
x packer working on kernel
x patch to bootdisks' fs' `/boot` bootloader to skip enabling the root disk prompt screen for the "Run system from hard disk" "no" case
x a way to actually build a working rootdisk on a fresh larger fs [technically yes; current process is very rube-goldberg-device]
```
Just for diskless installation:
```
x script change to work around stage 1 vs stage 2 /etc/maint runs when root is not on a floppy [sort of... see next bullet and note below]
. pick a better condition for running stage 2 /etc/maint that remains true after stage 2 is complete
. whatever is necessary to automatically pick the network install option
x maint patch to remove the prompt for and mount of an additional netmagic floppy fs
x add the netmagic disk contents (expected by the preexisting process to be mounted at /installopt) to the root disk fs for the ramdisk, and add them to the list of things copied from the root disk during the minimal root fs minidisk creation
```
Just for ramdisk + nfs:
```
. figure out how to skip the initial menu choices
. working out whatever is required for a rootdisk for regular use that mounts the rest of the system over nfs
```
Note about `/etc/maint` stage 2:

The condition I'm using to decide to do the stage 2 `/etc/maint` run (with `-c`) becomes false when the root fs is copied, such that if you pick certain menu choices you get back to the stage 1 menu; and there is a bug where if you break out of the stage 1 menu it deletes all the existing partitions. Needless to say this is not what we want.


## General notes on the situation

- There are a lot of files in the root directory that will need to fit on the ramdisk
- If we have a diskless system with a ramdisk root and most of the stuff is mounted over nfs
  - aix will let you just mount overtop of a mount point that is not empty, which should take care of most things where we need a minimal version present before the nfs mount
  - some things may have to always operate from the ramdisk -- I don't think /dev on nfs works, at least mknod does work across my current linux server nfs mount; we may have to have some script infrastructure to save dev changes from the stock off somewhere and recreate them at boot
- There is some logic in the `/boot` vga menu and bootloader specifically to support install disks made with `ezcustom`, which for instance enables workflows you otherwise don't get like having the first phase boot and set up the minidisks without user intervention; I should experiment with this and see if that's a better starting point for this

## what about bigger floppy images?

The ps/2 famously introduced 2.88mb disks, but
1) The floppy boot loader is hardcoded to expect 18 sectors/track disks

- Many of the 32-bit microchannel ps/2s that would have been the original targets of this only came with 1.44mb drives, so maybe it was seen as pointless to ship a 2.88mb version for a niche thing that would need a 1.44mb version anyway

2) When you put a 2.88mb disk image in virtualbox or pcem (with bios disk type configured) and try to access it in aix via the corresponding dev (e.g. /dev/fd0e) it behaves like there's no disk in the drive
- The ps/2 2.88mb be incompatible with whatever the later era pc fdcs that work with 2.88mb drives
- Alternately maybe they never try to enable it if your machine type doesn't indicate PS/2

But basically all i would be interested in at this point is support in the bootloader, so maybe i should just try to patch it and get it working with a manually created 2.88mb image

## Building a rootdisk

One thing needed to put more stuff on the rootdisk is to have a larger rootdisk; to do this i have to actually construct a rootdisk on a new filesystem from mkfs, not just modify the existing 1.44mb rootdisk

I tried to just shell script the preparation of identical disk contents, but this doesn't work -- I get errors about missing the console devices (`/dev/systty`, `/dev/syscon`, `/dev/console`, etc.) These messages come from `/etc/maint`, so the kernel is at least able to launch `init` which reads its config and runs `maint` -- the filesystem works at least that much.  But these are very possibly the first /devices/ it tries to use.

```
x Try to just make a filesystem with identical contents afaict [didn't work, see above]
x I took a backup of the rootdisk with the default options (restore -t indicates it's an "inode backup") and restoring it to a larger disk creates a working disk
x maybe something else like stock tar or some other tar from source [no]
. maybe linstall can just build one in place
```

Turns out the issue is just that the device nodes just have to be created for the right site; when you create them with mknod without specifying a site or with whatever call tar uses they are created for the current site (typically 1 in a standalone system)
But with mknod with an additional param with the sitename it creates them for the corresponding site (based on the entry in the current /etc/site for that sitename but typically for 31 generic)
```
# mknod foo b 12 34 generic
```
And restoring from the inode backup it creates device nodes with whatever settings they had saved
Idk if there are other site-specific files possible in general but this is the only hangup for the root disk.