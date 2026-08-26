([Moved.](https://codeberg.org/rakslice/leaix/wiki/Code-changes-for-larger-IDE-disks) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

So you have a machine or vm that supports larger disks and LBA, but the AIX PS/2 stock IDE driver has no idea what to make of this. Where might the disk CHS location handling be in it that would need to change to support larger disks?

(Of course there's always the problem of what to do if your [[machine doesn't support larger disks]] in the first place.)

Diving into the stock `hd.o` IDE driver, there are only three places that use the IDE I/O output vectors for geometry values:
- `hdcalc()`
- `hdparams()`
- `hdpark()`

`hdparams()` is a drive first time use initialization function which uses the IDE `0x91` drive parameter setting command which only uses a couple of whole-disk geometry values.

`hdpark()` is only used with the `lz` value to park the drives when shutting down.

This leaves `hdcalc()`. All of the actual geometry value output for I/O operations is done within `hdcalc()`. All the logical block address to CHS translation in already nicely wrapped up in this one function. And `hdcalc()` always works from a logical block number -- this means operations are already never internally specified using CHS values.

There are basically two things that need to change in the driver to work with LBA drives at a proof of concept level.

In `hdcalc()`, if the drive has more than 16 heads (a.k.a. tracks per cylinder), specify the geometry for the individual I/O operation in LBA mode instead. You do this by also passing `0x40` set in the flags, and then where the cylinder, sector, and head values would go, you pass 28-bits of logical block address as shown instead:

```
  /* ... */
  hd.start_track = start_track;
  hd.start_cyl = start_cyl;

  if (hdinfo[drive_num].trkpcyl <= 16) {
    /* ... the existing stuff for CHS drives goes here ... */
  } else {

    // extremely cheesy LBA28 impl. we're just going to assume LBA is supported
    // because the existing implementation was already broken for > 16 heads; this can't make it any worse

    outb(IDE_PORT_DEVICE_CONTROL, 0);
    outb(IDE_PORT_ERROR_IN_FEATURES_OUT,hdinfo[drive_num].wpcom >> 2);
    outb(IDE_PORT_SECTOR_COUNT,(int)hd.current_ide_io_blocks);

    outb(IDE_PORT_SECTOR_NUM_OFFSET, buf_operation_start_block & 0xFF);
    outb(IDE_PORT_CYL_LOW,    (buf_operation_start_block >> 8) & 0xFF);
    outb(IDE_PORT_CYL_HIGH,  (buf_operation_start_block >> 16) & 0xFF);

    outb(IDE_PORT_DRIVE_HEAD_FLAGS,drive_num << 4 | 0xa0U | 0x40U | ((buf_operation_start_block >> 24) & 0x0F));
  }

  return;
}
```

Then in `hdparams()` you need a small fix. In this legacy interface, there are only 4 bits for heads. Where it passes the maximum head value, you need to mask this with `0xf` so it doesn't clobber unrelated status bits by trying to `|` in a value larger than 15:

```
outb(IDE_PORT_DRIVE_HEAD_FLAGS,drive_num << 4 | 0xa0U | (hdinfo[drive_num].trkpcyl - 1U) & 0xf);
```

That this isn't the actual maximum head value doesn't seem to matter, at least not for LBA mode locations where the drive doesn't need to translate from a virtualized CHS location anyway.

And that's it. That's all there is to it.

This solution is good for up to a 2 gig drive but doesn't get through the install for a 4 gig one: the bad blocks check seems to face some problem on larger disks generally where it eventually stops actually doing disk i/o and exponentially slows down.

As a pie in the sky goal if I can get some simpler assembly-level function replacement fixes done maybe I can figure out this whole change as an assembly patch that is actually distributable.