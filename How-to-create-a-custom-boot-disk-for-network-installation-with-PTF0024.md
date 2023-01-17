There are a couple stock scripts in AIX PS/2 for creating boot disks:
- `custboot`, which wasn't updated to copy the additional `isadevcfg.info` file needed with PTF0024 so doesn't work with PTF0024-based custom kernels, and
- `ezcustom`, which creates a boot disk that can boot a PTF0024-based custom kernel fine, with a bunch of boilerplate to recreate the minidisk layout of the existing system, but has a weird flow that hangs after its own install disk, and either way as far as I can tell doesn't let you access the "`Run system from hard disk`" choice so I can't figure out how you're supposed to go on to the second stage of installation anyway.

So I use the following process to create a custom boot disk with my network driver for use with a network install, which is using the files mostly from the PTF0024 boot disk combined with the custom kernel build with a patchdeck based on the more normal installation boot disk output of `custboot`.

My `patchdeck` file contains:

```
pipedev:0x20087:4: 2 135 /dev/fm0h
dumpdev:0x70000:4: 7 0
rootdev:0x20087:4: 2 135 /dev/fm0h
swapdev:0x20087:4: 2 135 /dev/fm0h
dumplo:0:4:
nswap:25:2:     # 100 kB
swplo:335:4:    # 1340 kB
slow:1:2:
loc_site:31:2:
panicme:0:2:
glblflg:0:1:
generic_system:0:2:
ignore_sites:0:4:
cluster_id:0:4:
keytab+232:0x87878787:4:                map CAPS LOCK into CAPS LOCK
askboot:1:4:
bootpause:0:4:
```

My `proto` file contains:
```
goodboot
2872 16
d--755 1 0
   boot ---644 1 0 contents/boot
   backup ---644 1 0 contents/backup
   dcopy ---644 1 0 contents/dcopy
   isadevcfg.info ---644 1 0 contents/isadevcfg.info
   nvramcfg.info ---644 1 0 contents/nvramcfg.info
   restore ---644 1 0 contents/restore
   unix.gen ---644 1 0 unix
$
```

Disk creation:
```
echo "Insert original PTF0024 boot disk 1 and press enter"
read

dd if=/dev/fd0 bs=2048 count=1 of=goodboot

dsk=/mnt
mount /dev/fd0 $dsk
cp $dsk/boot contents/
cp $dsk/backup contents/
cp $dsk/dcopy contents/
cp $dsk/isadevcfg.info contents/
cp $dsk/nvramcfg.info contents/
cp $dsk/restore contents/
umount $dsk

cp /local/unix .

/usr/sys/bin/ldminit -c patchdeck -l unix

touch image
/etc/mkfs image -s18:1 proto <<EOF
260
1
1
EOF

echo "Insert blank disk for new kernel boot disk 1 and press enter"
/usr/sys/bin/fs2fd -o -b goodboot image /dev/fd0
```

I feel like there should be some way to customize what the default kernel name choice so I can give the custom one a more meaningful name, but for now I'm just naming it the default `unix.gen`.