([Moved.](https://codeberg.org/rakslice/leaix/wiki/How-to-create-a-custom-boot-disk-for-network-installation-with-PTF0024) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

## Creating a boot disk set

To do a network installation of AIX 1.3 you need a boot disk that has a kernel with the network driver you need; if that's not the stock kernel you need to make your own boot disk.

There are a couple stock scripts in AIX PS/2 for creating boot disks, but these aren't suitable for creating a boot disk equivalent to the original boot disks just with a custom kernel, for the reasons noted:
- `custboot` makes a disk similar enough to the originals, but wasn't updated for the PTF update changes to 1.3, in particular to handle the additional `isadevcfg.info` file needed for vanilla ISA machines, so isn't suitable for PTF0024-based custom kernels, and
- `ezcustom`, which creates a boot disk that can boot a PTF0024-based custom kernel fine, but adds a bunch of boilerplate to automatically recreate the minidisk layout of an existing system, and has a weird flow that hangs after its own install disk; either way as far as I can tell you get stuck in a loop because there's no way to access a "`Run system from hard disk`" choice so I'm not sure what use the disks created by this are supposed to be for anything at all.

So I use the following process to create a custom boot disk with a kernel with my network driver for use with a network install. This is using the files mostly from the PTF0024 boot disk, combined with the custom kernel build, and with a patchdeck based on the more normal installation boot disk output of `custboot`.

Create a text file `patchdeck` file with the contents:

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

Create a text file `proto` with the contents:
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

Create a shell script with the contents:
```
echo "Insert original PTF0024 boot disk 1 and press enter"
read foo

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

I feel like there should be some way to customize the default floppy disk boot menu's kernel filename choice to give the custom one a meaningful name, but I can't find it, so since for now I'm stuck with the menu where the default is `unix.gen` I'm just calling the custom kernel this, to be practical and not have to type something in every time.


Run this in a scratch directory with `contents/` to put together the disk contents and then make the boot disks with two blank disks (/ disk images).

## Doing the network install

Basically then to do a network install you need:
1. The two boot disks with your network driver, such as those created using the above process
2. The "install" disk from PTF0024 (create a writable working copy -- this is the root and swap disk for the first stage of the install where the partitioning happens)
3. The PTF0024 Network Installation Option disk (the `netmagic.U436295` image in the original PTF0024 disk set)
4. An NFS v2 server with the Base Operating System `opsys` single file version -- you can create this from the BOS floppy disk set by following the directions in the [U436295 release notes](http://ohlandl.ipv7.net/AIX_1-3/AIX_PTF0024_U436295.html) under "`CREATING INSTALL IMAGES FOR NETWORK INSTALLATION`", but take note you'll need to increase your `ulimit` from the default silly value as that will be hit even when you're creating `backup` output files on NFS.

Any NFS v2 server should suffice; I'm using a Debian 8 box I use for other ancient rather unsafe NFSv2 dinking around, where my export has `(rw,sync,no_subtree_check,no_root_squash)`. If you're accessing the NFS server via NAT (such as slirp) and the server is going to see random high port numbers trying to access it you'll need to add `insecure`.

When doing a network install, the first minidisk setup stage of the installation is the same as a PTF0024 disk install, but after booting from HD for the first time you choose "Network Install", insert the netmagic disk, and answer the prompts for network and server details, and then it installs BOS straight from the network.

## What then

You still have to follow the normal PTF0024 procedure for starting from the boot disk again in single user mode and applying the patches before you can boot.  You can at least manually setup and mount your NFS and get the U436295 update from there to avoid more floppy swapping. There's no way to transfer a multi disk update disk set with a `restore`/`backup` like you can the product disk sets, but <a href="https://ardent-tool.com/AIX_1-3/AIX_PTF0024.html">Ardent Tool's copy of the "AIX 1.3 PTF0024" page</a> actually has live links for the single file image versions `U436295.img` and so on. These downloads there are a little bit corrupted, with all the `\n` (`0a`) replaced by `\r\n` (`0d` `0a`) -- probably having come through an FTP client accidentally set to ASCII mode on some part of their journey there -- but it is at least totally information-preserving; writing a smol python script or similar to convert them back will be left as an exercise to the reader.