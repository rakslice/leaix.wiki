([Moved.](https://codeberg.org/rakslice/leaix/wiki/machine-doesn%27t-support-larger-disks) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

There's a page about modifying the stock AIX PS/2 IDE driver with [[Code changes for larger IDE disks]].

But what if you want to use an older PC that doesn't even support larger disks in the first place?

## Background:

To recap the original PC IDE disks situation generally, the legacy AT disk interfaces left a bit of a problem situation:
1. BIOS Interrupt 13h disk I/O API (used by DOS etc.) is limited to 1024 cylinders but supports >16 heads
2. The classic CHS (cylinder/head/sector) addressing mode of the IDE interface itself used via I/O ports is limited to 16 heads but supports >1024 cylinders

The common subset of these two limitations is 1024/16/63 ~= 503MiB (~528MB), giving us the classic limit.

This 1024/16/63 limitation is remedied by introducing extra layers that do transformations of the addresses behind the scenes to present a transformed geometry that makes things work.

In a classic operating system like DOS it just always uses Int 13h, so if the BIOS can internally present a transformed geometry that gives >16 heads, backed by some other addressing representation that's larger in a different way, that's good enough for DOS.  The modern classic version of this is LBA (logical block addressing), where the BIOS presents a transformed geometry good for int13h backed by requests to the IDE interface directly that have a single absolute sector number address rather than CHS; where the disk supports it, you just need to set a flag in the request to indicate LBA addressing and then the meaning of all the address byte fields change.

In any kind of more modern PC OS, usually Int 13h is used for initial loading while booting, but at some point the OS switches to its own drivers which talk to the IDE interface directly. For newer OSes, in their IDE driver they will recognize a disk supports LBA and use it automatically.

The BIOS presents a CHS geometry of the disk, notionally intended for use with Int 13h, in the form of the Fixed Disk Parameter Table (FDPT), which things can find the location of by reading an interrupt vector.  In the case of a disk that being presented as a transformed geometry by the BIOS Int 13h routines, the FDPT will usually have these transformed values.  Either way the total number of sectors of the drive is guaranteed to be at least as many as implied by the FDPT values.

There are also IDE commands that the drive provides for querying its size parameters potentially including a CHS geometry (which may or may not match the drive's physical platters etc.)  This is what the BIOS uses for auto-detecting the size and geometry of the drive in the first place.  More modern operating systems which have IDE drivers that use the IDE interface directly and support LBA usually also use these same commands to query the drive details rather than using the information in the FDPT.

The pre-EIDE stock IDE drivers in older OSes like AIX PS/2 are a sort of hybrid in this regard, in that the OS only uses int 13h for booting, and then the driver loads and uses IDE directly, but it can't query the drive directly for its geometry information and so the OS depends on the information in the BIOS-provided FDPT in all cases.

## So your machine doesn't support large disks

But what do you mean, specifically?
1. The BIOS configuration just tops out at 503 MiB, there's no way to configure larger drives there, but with that said they work, with reduced capacity
2. Or, something worse happens, like the BIOS hangs when detecting the drive at boot

## Pieces to solve this:

1. If you have BIOS disk auto-detection hangs at boot, not just limited disk size, you'll need to work around it somehow. Check for updates for your BIOS that address the problem. Disable disk auto-detection and manually configure the disk with a reduced size.  And some drive-maker-specific versions of overlay software let you override the drive's reported size to work around BIOS problems.

2. To basically detect the larger drive and provide a suitable FDPT, use Dynamic Disk Overlay software.  The most common one is Ontrack Disk Manager. (IBM Disk Manager is a bespoke version of this.) Use the `/n` option for its "BIOS Standard Mode", so that it doesn't use a protective partition which would require the use of Int13h or its own drivers. We're just here for the FDPT and just enough Int 13h to boot, we're not here for the heavily Int 13h DOS and proprietary drivers feature sets of these software packages.  Create a small ~100mb dos partition and delete the proposed extended partition for the remainder, leaving the rest of the disk empty.

3. You'll need an AIX IDE driver that even supports larger disks (see above), because we're relying on its ability to use a disk that the FDPT reports has more than 16 heads by sending I/O requests with LBA addressing, something the original stock driver doesn't support.  Even using a disk overlay just to provide a larger FDPT to an OS that talks directly to the disk is already very much an off-label use of the sort of disk overlay software we're using; it might be possible in theory to have a disk overlay that presents an FDPT a larger disk as having more cylinders but sticking within the 16 heads supported by the old IDE CHS support, but then translates in a different way that is compatible with Int 13h for bootloading, but that seems very *very* off-label for the sort of disk overlay software we're using.

4. To have the installation process see the larger FDPT, you have to chainload the install floppy from DDO's "press space to boot from floppy" prompt rather than booting it directly.  However the DDO's chainloader doesn't want to boot a floppy without a normal BPB disk signature that that the AIX boot floppies don't have. To get around this, you need to chainload something else that can then chainload a floppy with no signature. A copy of [bootgrub](https://q4.github.io/bootgrub.html), a FAT-based grub install in a floppy image, will do nicely.  To chainload an unsigned floppy from grub, you'll need to edit its normal floppy boot settings to:
```
rootnoverify (fd0)
chainloader --force +1
```
Since bootgrub is a FAT-based grub install, you can edit its `menu.lst` with DOS edit or similar to make the change permanently.

Once you've gotten through the first stage install, you can use the initial hard drive bootloader's boot from floppy prompt to avoid having to do the two-stage chainload again.

5. In the final state, when you've got a fully updated system, you'll want to actually boot from the hard disk. But booting the hard drive kernel from the hard drive bootloader with the dynamic disk overlay leaves the system in a bad state.

It will init and use the geometry from the FDPT okay, but then right as the system finishes the boot, as it does an `iret` to activate the newly constructed global descriptor tables, you get an Invalid TSS (Task State Segment) error:

```
911-450
SYSTEM Mode Trap: trap type 0xa
...
911-454 ... eflags=7286 ...
```

The [CPU flags value](https://en.wikipedia.org/wiki/FLAGS_register) there indicates that the Nested Task flag (`0x4000`) is set, which it shouldn't be; AIX is the OS and its TSS wasn't initialized yet.  Obviously the Dynamic Disk Overlay was up to something, but it's served its purpose in providing FDPT information with the larger actual disk size to the bootloader in real mode, which the bootloader has already passed to the kernel, and letting the bootloader load the kernel via Int 13h, and now we just want the overlay gone until the next boot.

This where a further added workaround in the customized IDE driver comes in:

```
int mask_eflags_bits(unsigned int mask);

void fix_ddo_impact()
{
  int prio;
  int cur_eflags;

  prio = splhigh();

  cur_eflags = read_eflags();

  if ((cur_eflags & 0x4000) != 0) {
    printf("shd: Current cpu eflags 0x%x indicate we are in a nested task (0x4000)\n", cur_eflags);
    printf("     This situation can be caused by a dynamic disk overlay.\n");
    printf("     If so it's done its job getting us the FDPT params and we can clobber it.\n");
    printf("     \n");

    cur_eflags = mask_eflags_bits(~0x7000);
    printf("shd: Force reset eflags, now 0x%x\n", cur_eflags);
  }

  splx(prio);
}

int hdinit(dev_t dev)
{
  fix_ddo_impact();

  /* ... */
```

```
/* eflags.s */
        .text
        .globl read_eflags
        .align  4
read_eflags:
        pushl   %ebp
        movl    %esp, %ebp
        pushfl
        popl %eax /* return directly via eax */

        movl    %ebp, %esp
        popl    %ebp
        ret



        .text
        .globl  mask_eflags_bits
        .align  4
mask_eflags_bits:
        pushl   %ebp
        movl    %esp, %ebp

        movl 8(%ebp), %eax
        pushfl
        andl %eax, (%esp)
        mov (%esp), %eax
        popfl

        movl    %ebp, %esp
        popl    %ebp

        ret
```