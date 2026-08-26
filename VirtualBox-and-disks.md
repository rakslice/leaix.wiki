([Moved.](https://codeberg.org/rakslice/leaix/wiki/VirtualBox-and-disks) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

I generally run with the VirtualBox for AIX 1.3 with the machine type set to Other Other/Unknown; I'm not sure if that has any bearing on this.

In general I accept the default of a maximum number of files/inodes of 10% of the number of blocks.
I generally use about 350000 blocks for the largest filesystems (`/`, `/u`). I haven't thoroughly tested what might be possible with larger ones.

## IDE

AIX 1.3 with further updates adds support for regular ISA PC clone hardware (see IX36944 in http://ohlandl.ipv7.net/AIX_1-3/AIX_PTF0024_U436295.html).
This means support for commodity IDE hard drives of most such machines.

Contemporary generic systems when AIX 1.x was still relatively recent (486 to Pentium II or so) let you use commercial unix systems with large disks in so called "normal" mode, with > 1024 cylinders, and head and sector counts under the normal limits (16, 63) for compatibility with the legacy AT/IDE I/O interface. On such a machine (or an emulator for the same such as 86box) you can disable LBA in the BIOS setup, either as a simple toggle somewhere, or though the 'Auto Detect HD' type operation, such as the ones that give you some numbered choices where LBA is the default and this real geometry choice is typically what you get if you enter "1" and is sometimes referred to as "`NORMAL`". (See the red box in the second picture at https://retrocomputing.stackexchange.com/questions/19622/how-can-i-tell-if-my-old-pc-supports-137-gb-hard-drives)

> The “Large” method stores physical geometry information in the FDPT. That breaks operating systems which read the FDPT and then use the BIOS INT 13h interface to access the disk. However, an operating system which reads the FDPT and accesses the disk directly can obtain the expected information that way.
- Michal Necasek, https://www.os2museum.com/wp/the-fixed-disk-parameter-table/


VirtualBox and Bochs<sup>[<a href="#footnote-1">1</a>]</sup> always run with LBA enabled for drives over 1024/16/63 (~503MB). (See https://tldp.org/HOWTO/Large-Disk-HOWTO-4.html) They don't have a way to disable LBA and just use >=1024 cylinders directly as-is, which is what you did at the time to use large disks with xBSD and commercial Unix.  

This means that what works in AIX in VirtualBox with IDE drives with the stock driver is drives of at most 503mb (ones with at most 1023 cylinders at 16 heads 63 sectors/track.)

The driver only supports the earliest single-channel IRQ 14 controller setup, so this means you can have at most 2 drives.

So you are somewhat space constrained with 2x 503 MB.

See [[Code changes for larger IDE disks]].

<hr>

Every once in a while under sustained disk activity, the system will cough up a message on the console:
```
hdintr: null pointer
```
and freeze the entire system solid until you reboot.

Judging by the AIX 1.x naming convention, `hdintr` is the hd interrupt handler callback function; I assume this error case represents some kind of race condition where with host-backed virtual disks the operations can complete sooner than the driver was designed to expect, and so the driver is just in a bad state at the time the interrupt for the operation it just completed occurs.

Disabling host i/o caching on the adapter in the VirtualBox configuration makes these subjectively less frequent, but they don't go away entirely, and i/o is way slower.

If it's true that this is an interrupt handler race condition, in principle you might be able to avoid this by slowing down interrupts on the VirtualBox piix3 IDE controller with
```
VBoxManage setextradata "your vm name here" "VBoxInternal/Devices/piix3ide/0/Config/IRQDelay" 1
```
to avoid the hangs, at the expense of a loss of performance. I haven't tried this.
See the reference to `IRQDelay` in https://www.virtualbox.org/manual/ch12.html for more info.

See [[investigation of hdintr: null pointer]].

## SCSI

In the PTF 0024 release notes http://ohlandl.ipv7.net/AIX_1-3/AIX_PTF0024_U436295.html there is a note:

>IX44814 Support has been added for Adaptec SCSI adapter on ISA bus.

Judging by the era this would be the 16-bit bus mastering adapter AHA-154x.

BusLogic adapters including the model emulated by VirtualBox (BT-958D or so) supported an Adaptec AHA-154x compatibility mode as it was a very common lowest common denominator card of the era for rare OSes to have driver support for.

For AIX 1.3 you need more compatibility with the Adaptec adapter than is normally offered by VirtualBox's emulation of the BusLogic adapter for it to even detect the card, but there's a `setextradata` setting for that.

```
VBoxManage setextradata "your vm name here" VBoxInternal/Devices/buslogic/0/Config/AdapterType "AHA-1540B"
```

There is an additional parameter to enable the IO address range starting at `0x334` on the card, but it looks like this is the default on the first card anyway:
```
VBoxManage setextradata "your vm name here" VBoxInternal/Devices/buslogic/0/Config/ISACompat "Alternate"
```

These parameters are essentially undocumented; your only recourse is to go fish around in the source code: https://www.virtualbox.org/svn/vbox/trunk/src/VBox/Devices/Storage/DevBusLogic.cpp
and look for the `pfnCFGMQuery`*`Def` calls and see what the output parameter values are used for. 

The upside is that this works with AIX 1.3, with or without accompanying IDE drivers, and gives you the possibility of having more space without even messing with multiple small drives. The downside is that this is even less stable than the IDE driver, with I/O operations hanging without even an error message (though it doesn't hang the whole machine; the process doing the hung I/O op gets stuck in the `D` state forever).

There is an additional wrinkle that after an AIX session where the Adaptec driver was operating, if you restart within the same VM session the Adaptec driver reports
```
Board not really there
```
and the system attempts to proceed without detecting any SCSI drives.

I've found that VirtualBox is not able to boot the default bootloader you get from an AIX install with the boot volume on SCSI with the U436295 update applied, unlike IDE.  As the author of the original AIX 1.3 bochs guide from way back when noted, using a third party boot loader like BTTR software's `bootmgr` can help, but not always -- it seems to depend on some unknown factor I haven't identified; for instance it worked for me with a single 4gb SCSI drive but not with multiple smaller SCSI drives.



<hr>

### Footnote 1
<p>
   VirtualBox and Bochs have open source lineage and relevant code in common for the IDE controller implementation and BIOS, and this 
   is why they have exactly the same situation for this.
  (<a href="#ide">Back to IDE</a>)
</p>
