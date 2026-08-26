([Moved.](https://codeberg.org/rakslice/leaix/wiki/AIX-Install-CD) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

(I now have a sort of canned process for bootstrapping this in a vm, see https://codeberg.org/rakslice/aix_run_automation)

So i've got a quorum of things:

- a very initial preliminary just-starting-to-work here-be-dagrons experimental ide driver based on heavily cutting up one for unixware, that will run disks in lba mode which i've arbitrarily cut off at 8gb because that appears to make the installer not too unhappy, and will run atapi drives well enough to work with the primitive aix cd infrastructure https://github.com/rakslice/ide
- a ramdisk driver ported from netbsd, which can be used as the root disk, and can have the initial image prebuilt into the kernel https://github.com/rakslice/aix_ramdisk
- scripts to create a combined root and net disk for use as that ramdisk image, where there is a replacement `instructions` script for the network install option to do a CD install instead, and where stuff has been patched out in the /etc/maint installation program to skip unnecessary disk swaps etc https://codeberg.org/rakslice/aix_root_net_disk
- a modified upx that can pack an svr coff binary with aix magic such as the aix kernel so we can get the kernel with that ramdisk image down to fitting into a relatively smalller amount of space https://codeberg.org/rakslice/upx_aix_ps2
- scripts to create a stripped down custom boot disk, configured to use that ramdisk root, and with enough space freed by removing unnecessary standalone tools such that you can fit that packed kernel on it as still a single hd floppy that will work with the existing bootloader https://codeberg.org/rakslice/aix_customboot

For more background and thinking that led to those things see [[Netbooting]].

This basically leads to a point where we can tie the whole mess together with some installation CD creation scripts:
https://codeberg.org/rakslice/aix_cd

Basically what `make_iso.bash` takes as input files not supplied in the repo:


`image` - the boot disk image, which you can eventually produce by `aix_customboot` after going through the above other things like building a ship in a bottle

`original_images/*` - all of the single file images of all of the lpp software (for `installp`), and the single file images of the updates (for `updatep`.) See `original_images.sha256sum` for the file names i have used. 

  You can create single images for multi-disk lpp software using the "CREATING INSTALL IMAGES FOR NETWORK INSTALLATION" instructions from [the U436295 release notes](http://web.archive.org/web/20251108221520/https://www.ardent-tool.com/AIX_1-3/AIX_PTF0024_U436295.html). idk if the checksums of these are reproducible because of the timestamps.

  The only copy i've found of the single-file update images are [Ardent tool's](https://ardent-tool.com/AIX_1-3/AIX_PTF0024.html), which have been through a LF->CRLF mangle presumably by ftp ascii mode download on a dos machine, but you know what to do, and the checksums will match once they are fixed.

Other things that are just there for my installation scripts to also install:

`atahd.o` - the replacement ide driver (obviously in addition to the one built into the kernel in the image which is used until you're booting from the machine and have updated it)

`leaix.tar` - my amd pcnet pci driver, the project you're on

What the script runs on:

The script runs on a linux system with `genisoimage`. I use the same Debian 8 32-bit VM that I use to host my NFS <4 mounts for ancient ps/2 aix clients and such.

So what can you use the produced install CD with hardware wise:

A current (~7.1+) virtualbox vm configured with os other-other/unknown (not the 64-bit one), with an hd on the ide primary controller, and the CD as ide secondary device 0, and with a floppy controller with an empty drive added (it will worth without but the kernel's unwanted floppy tape drivers and such detection takes longer to time out on boot). I use the pcnet-iii networking with nat, and disable the usb and audio because they aren't supported.

The flow of the installation with this CD:
1. Boot off the CD, you'll have to fill the nvram settings like time zone the first time; then choose `Boot from Diskette`, and enter through the defaults (So `Run system from hard disk` No).  This will use the ramdisk preloaded disk as the root disk; the kernel will boot and launch the first phase partitioning and mini-root creation; you can just "install with current choices" if you had a 2gb+ hd, the default config i have there with the 350000 block or so `/` and `/usr` seem to be the largest sizes that don't make the install unhappy.
2. When that's done it will prompt you to reboot; we just want to reboot off the CD "diskette" again so leave it there and press enter to reboot
3. Choose the "diskette" again but this time at `Run system from hard disk` press space to change it to Yes and press enter. This will use the just-created hd mini-root as the root, and perform the base operating system install. It will prompt for installation media; just choose `Network Install`, to get to our custom installation script (it may prompt for network settings; just accept them -- they won't actually be used).
4. The script will access CD and copy the opsys image to the hd, and then the installer will restore the image to install it.
5. When that's done, continue with the post installation, choose normal or automatic login as you like, then choose Continue Installation and then as directed End Installation (there's a bit of a bug and you need to actually do this to get out of the initial installer loop). When prompted press Enter to reboot from the CD "diskette" once again.
6. Since we need to do the minimal patching and driver installs to get the just-installed stock 1.3.0 base system to even boot, choose diskette and `Run system from hard disk` once again. You'll be prompted to enter single user mode, say `y` enter. There's no root password configured yet so just enter.
7. Our modified installer left a script behind for the patching and driver installs you can run:
`/installopt/finishinstall.sh`.
When it gets to installing the U436295 update image (the part of the PTF0024 update with the updates for the kernel and base operating system), you'll be prompted to manually say what parts of the update you want to apply; choose `5` for "All of the Above Updates" and `y` to continue without reviewing the details or just enter to review them.
8. At the end of the script it will `halt` rather than rebooting; take out the CD so we boot from the HD kernel. If you're using a VM, power off the VM and start it again. (This is so that the bogus idea of system time left by the mangled legacy time handling previously will be replaced by the actual time for the now-patched working time handling.)
9. The system will boot into multuser mode, and it should now do its first time setup which includes a kernel rebuild, which will prompt to reboot. Press enter.
10. From here on, i need to rework this at some point to have smaller modular pieces, but for now you can `cd /installopt` and run `./install_rest.sh` which installs various other installp packages. It will start by prompting you to put the CD back in.
A few things in there prompt for stuff:
- The tcp/ip package asks what to use for the ip (for virtualbox NAT use 10.0.2.15)
- The other 3 `updatep` update packages will ask what updates to install, which you will have to revisit on your own if you choose something other than the 'all of the above' type option.

Bugs/Notes

The net configuration commands are e.g.
```
ifconfig eth0 10.0.2.15 netmask 255.255.255.0
route add net default 10.0.2.2 10
```
You can put these in `/local/rc.tcpip.local` to have it configured automatically at boot.

At some point something in there will replace the `/dev/rcd0` major 3 minor 64 or so device node for the secondary device 0 CD-ROM with one with different values, at which point CDs won't mount or detect properly; just delete it and recreate with the right values with `mknod`.