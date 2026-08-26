([Moved.](https://codeberg.org/rakslice/leaix/wiki/VirtualBox-and-RAM) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

## VirtualBox and RAM (or: getting more than 16mb in AIX on non-PS/2 machines)

Well, not just VirtualBox, but that's my motivation.

In a default AIX PS/2 config in VirtualBox you get ~3300 pages (13.5 MB).

AIX PS/2 appears to require [the interrupt 0x15 ah=0xc7 memory map API](http://www.ctyme.com/intr/rb-1611.htm), which has very little support outside of IBM PS/2 machines, and without it is limited to <16MB of memory which is all it can find out about through the traditional extended memory bios calls.

It's actually the bootloader `boot` that's responsible for calling this while in real mode 16-bit code and passing the resulting memory map in to the kernel -- as evidenced by the presence of the corresponding struct in the AIX headers with a description of this in the comments.

Patching the bootloader to not do this and instead give a canned map -- with amounts that also agree with the information available through other supported BIOS calls -- causes it to make available the full RAM of the VM. But see the instructions in the PTF0024 U436295 release notes for changing the kernel virtual address range to avoid corruption with memory amounts over 80mb.

## Very little support, but what exactly?

Coming back to a comment I made about this many years ago:

> in pcem with a VS440FX-based config (just the first emulated system I happened to try) it has no trouble using 64MB, or even 256MB if I make the required kernel config change for >64MB from the U436295 Release Notes

I actually wrote that down and then forgot it working in pcem even happened! "VS440FX" is the Socket 8 Intel VS440FX (Venus) board, and sure enough testing it in 86box now with a quick AIX install it detects my 64mb config and shows ~15000 pages no problem.

That was a lucky bit of luck. Doing a quick survey of non-ps/2 systems in 86box, I find that these ones support int 0x15 ah=0xc7:

socket 3
- ibm pc 330 (type 6573) [opti 802g]

socket 5
- ibm pc 3x0 type 65x6 [430fx]
- intel advanced/zp (zappa) [430fx]

socket 7 single v:
- intel advanced/as [430fx]
- intel advanced/atx (thor) [430fx]
- intel advanced/ev (endeavor) [430fx]
- intel advanced/ma [430fx]
- packard bell pb640 [430fx]

socket 7 dual v:
- intel cu430hx (cumberland)
- intel tc430hx (tucson)
- gateway 2000 hitman [430vx]
- dell dimension xps pxxxa/mxxxa
- packard bell multimedia c110 / pb68x [430vx]

socket 8:
- intel vs440fx (venus)
- intel ap440fx (apollo)

Other than ym430tx (yamamoto), which doesn't support it and that makes sense because it's understood to be a licensed asus txp4, intel board systems in this socket 5-8 era supported by 86box but not listed here probably just didn't post with my configuration so i couldn't test them far enough to tell one way or the other.  A lot of the other manufacturer systems that support `ah=0xc7` line up with times those vendors would have been in a time to market crunch and probably using intel-provided reference designs with bioses as-is, like the concentration around 430vx.

Even support of int 0x15 ah=0xc7 by IBM's own non-PS/2 machines in 1993-94 when AIX 1.3 was not yet a cancelled product was hit or miss, with support on the PC 330/350 but not some models of the valuepoint which were explicitly listed as supported in the PTF0024 release notes.

Beyond what I found from testing, there is very little documentation or even usenet discussion of issues with `int 0x15,ah=0xc7` this that mentions any specific systems supporting it, and what there is centers around later intel ones, like these socket 8 ones as well as pr440fx, dual pentium pro nightshade, and slot 2 440gx and 450nx

## amounts that also agree

On a system where int 0x15,ah=0xc7 isn't supported, if I replace `boot`'s int 0x15,ah=0xc7 routine with one that just reports a canned value of the actual amount of RAM the system has, it works great; mission accomplished, right?

However if the patched routine reports a different amount of RAM than the system has, then it is ignored entirely and goes back to the ~16MB ceiling. Even if it is a lower amount of RAM such that all the reported RAM is definitely available.  So clearly some kind of other mechanism is being used to check or validate the result, but what?

I think `boot` runs entirely in real mode -- it switches to 32-bit mode in the process of first jumping to the kernel's entry point, so `boot` can't be probing, it can only use what it can find out about via other memory bios calls, or maybe some kind of cmos or memory map values available somehow, even one that doesn't give the actual value but just rolls over such that it can be used as a check on the value. But I can't locate anything like that in the code.  By contrast, the kernel, while not being able to do real mode stuff like int 0x15,ah=0xc7 itself, could just probe directly, but I can't locate anything like that in the code.

Anybody with any bright ideas please let me know.