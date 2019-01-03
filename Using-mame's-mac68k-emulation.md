# Overview
This is an effort to improve the usability of MAME's mac68k emulation while improving emulator accuracy.  In order to provide usability features without compromising the accuracy of the driver, a pseudo-nubus card is used.  This nubus card doesn't physically exist in the world, but it could.  Everything it does can be replicated in a real physical nubus card.

The maciici driver has been the primary focus in this effort.  When using these features, it is the preferred driver to use.

Highlights:
* Mouse cursor synchronization.
* "flat" hard disk image loading.  This allows loading the disk images used by minivmac and BasiliskII in the MAME emulator.  Currently it only supports images up to 256MB.
* File transfer between host and emulated Mac.

## nubus_image
The nubus_image virtual nubus card provides the conduit for communication between host and emulated Mac.  It has a Declaration ROM that provides the driver for the disk image support.

### Mouse synchronization
The nubus card provides a register containing the mouse position within the emulated window, or from the mac's perspective, the absolute position of the mouse cursor on the screen, much like a light gun.  A separate INIT file is needed on the emulated Mac in order to use this.  The INIT could be integrated into the declaration ROM of the card, but for the moment is omitted.

### "flat" hard disk image
Nubus cards have a 256MB "super space" address range.  Support for "flat" images is provided by mapping the image file into the 256MB super space of the nubus card and treating it as if it were a RAM disk image.  This approach is simple and fast, but is limited by the available address space.

Nubus cards in Macs are bootable, but only if configured in PRAM by the Startup Disk Control Panel.
Declaration ROMs can contain a boot record that contains code to be run if the card is configured for booting.  The nubus_image card implements this record, but the Mac ROM will _only_ load that record if the PRAM tells it to.  One option with MAME is to configure the PRAM file before booting to cause the emulated Mac to boot from the nubus_image card.

### File transfer
The nubus image card implements a series of registers to allow transferring files between the host and emulated Mac.  This requires software on the Mac in order to run.  There are import and export tools, similar to minivmac's.

## ROM SIMM
Many 68k Macs, including the IIci, have a ROM SIMM slot.  This allows installation of a SIMM containing up to 8MB of ROM, which replaces the mac's built in ROM.  Rudimentary support for the ROM SIMM has been added to the maciici driver using the -cart option.

## MESS Tools
In the roms/ directory of the repository is a file called MESSTools.cpt.hqx.  This contains the software and source code to use the above features:

### MESS Driver
This is the driver and declaration rom boot record contained in the nubus_image card's declaration ROM.  This allows the disk image support to work, and is always present (it's in the card's ROM).

### MESS Mouse
This is an INIT to install into the system folder of the emulated Mac.  This will keep the mouse cursor in sync inside the MAME window.

### MESS Import
Imports files from the host into the guest.  This is an app that gets run from the emulated Mac, and when the "Import files" text is clicked, it will cause the MAME UI to pop up a file selection dialog.  Select the file (one file at a time) to import into the Mac.  Once selected, MESS Import on the emulated Mac will open a Save dialog to choose where to save the imported file.

### MESS Export
Exports files from the guest to the host.  This will always put the file into the directory MAME is running from.

## Using it all

In order to use these features, use the following options:

mess64 maciici 
* -ramsize 16m
* -window
* -resolution 640x480
* -nbc image -disk tmp.img
* -harddisk1 mac7.chd
* -cart romsimm_image.bin

mess64 maciix
* -ramsize 128m
* -window
* -resolution 1152x870
* -nbc image -disk tmp.img
* -cart romsimm_image.bin
* -harddisk1 mac7.chd

Use of 128mb is recommended on GLUE based machines because the decoder's banking isn't completely emulated, and 128mb works around the issue by fully populating what would be both ram banks.

The maciix emulation implicitly adds a 4*8 nubus video card, which has a maximum res of 1152x870 at 8bpp.