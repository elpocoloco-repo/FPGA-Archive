A nice companion to Next186 PC core for SiDi128 users. Ported from Tang486 : https://github.com/nand2mario/486tang

Supports : 

- 1 Floppy Disk
- 2 Hard drives (1 boot + 1 additional)
- 1 CD-ROM
- RAM adjustable from 2 to 32 MB
- Adlib sound support for older games
- Sounblaster / SB Pro 2/ SB16
- Gravis Ultrasound sound card
- MIDI MPU 401 support on port #330 using the SiDi128 expansion slot
- Joystick and mouse support
- TSENG ET4000 VGA/SVGA video card with VESA support. Resolution is limited to 640x480 8ppp (256 colors) though.
- CPU is running at 40Mhz but is somewhat only equivalent to a 486SX25 due to the way the core is built (landmark benchmark states the CPU is equivalent to a 91Mhz AT). I restored a bit of the L2 cache of the MiSTer (64 KB) in order to speed up things a bit (as far as Tang486 core had none of it)

A majority of the DOS games (and demos too) in VGA 256 colours produced up to the mid-95 are running perfectly fine in full speed including the CD-ROM based titles (eg: Full throttle, 7th guest, Megarace...). The DOS titles like Sim City 2000 and similar type that use SVGA 640x480 256 colours resolution are a tad slower but pretty playable nonetheless. Windows 3.1/3.11 as well as Windows 95/98 both boot and are usable with light applications and games. The weak point is the 3D games. Apart from Doom/Doom2 where you get a decent frame rate in high detail (18-20fps) due to the fact they make no use of the FPU, don't expect to run Duke Nukem at a decent frame rate (Quake is a no-go as you need the FPU to boot it)

Now a few instructions to get this thing going. Just like it's the case for Tang486 core, you need the boot Hard drive to be prepared as the core doesn't include any BIOS. In order to do so, use the tool AO486-bootprep-windows.zip contained in this folder.

Just unzip the package (with the 2 BIOS files) in a folder, along with the VHD drive image you want to boot from (for example the image you are already using with Next186 core), then open the *.exe tool, point your drive image to convert into a boot drive for AO486, select the amount of RAM you want for your system (between 2 and 32) and click "create AO486.VHD" button. You're done, just place the prepped drive image along with your RBF on the SD-card and you're good to go. Once booted if you want to mount a second drive (D:) you can straight use a standard VHD (no need to prep it, it's only for the boot drive).