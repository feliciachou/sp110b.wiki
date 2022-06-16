# Microsoft Virtual PC
Microsoft Virtual PC is a virtual machine software that can be compared to an x86 computer on Mac OS and Microsoft Windows operating systems, and install and execute an operating system on it. Originally developed by Connectix Company, it can only run on Mac OS at first, and later changed to cross-platform, called Connectix Virtual PC. Microsoft acquired the software in 2003, renamed it Microsoft Virtual PC, and used it in Microsoft's training courses (such as MCSE's training courses) for analogy purposes.

On the Mac OS X version using the PowerPC processor, Virtual PC's analog "uses" the Intel Pentium 4 processor and 440BX series baseplate; on the Windows version, it uses the computer's own processor. A standard SVGA VESA graphics card is used on the analog computer and is compatible with the S3 Trio 64 PCI 8MByte VRAM version. The base version uses BIOS from American Megatrends Incorporated (AMI). And there is a "built-in" Creative Labs Sound Blaster 16 plug-and-play sound card (on Vista or when running an analog Vista environment, use Vista's own sound system, because Vista does not support Creative Labs Sound Blaster) and DEC 21041 or Ethernet network card for DEC 21140.

Even though Virtual PC compatibility is high, not all software will work properly in Virtual PC because those software may use some undocumented hardware or use some unsupported opcodes. For example, in VirtualPC 2004 SP1, if there is a printer using LPT1 port, the virtual machine cannot recognize it. This bug was corrected in Virtual PC 2007.

The Macintosh version of Virtual PC uses dynamic recompilation to convert x86 machine code to the equivalent PowerPC machine code, allowing the Mac to run standard PC programs.
The Microsoft Windows version of Virtual PC also uses dynamic recompilation, because it can execute x86 machine code in user mode and virtual 8086 mode, so it just converts the x86 machine code from kernel mode and real mode to user mode.
Usually some client-side calling libraries are also provided (especially using some client-side extensions) to speed up the analogy or provide more functionality like integrating the original execution host environment variables.

### History
The first generation of Virtual PC was introduced in June 1997 for Apple Computer. Four years later, in June 2001, the first-generation Windows version of Virtual PC, version 4.0, was also introduced. The current latest version is 2007 SP1. Microsoft Virtual PC was replaced by Windows Virtual PC, which was built into some versions of Windows 7.

### USB　Support
Before the launch of Virtual PC 2007, the public expected the new version to support USB devices, because the Mac version of Virtual PC can use USB devices. However, as a result, this function has not been added, so that users still have to continue to use its competitors VMware or VirtualBox when USB support is required.

### Alternatives to Virtual PC
PC
* VirtualBox
* Bochs
* VMware
* QEMU et al.


Mac
* Parallels Workstation
* iEmulator
* VMware Fusion
* Execute QEMU via Q (emulator)
* VirtualBox

References :
https://zh.m.wikipedia.org/zh-tw/Microsoft_Virtual_PC