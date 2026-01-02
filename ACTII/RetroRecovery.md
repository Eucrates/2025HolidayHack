<img src="../images/RetroRecoveryBanner.png"
		alt="Retro Recovery Banner"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/RetroRecovery.png"
		alt="Retro Recovery Banner"
		style="display: block; margin: 0 auto"/>

Mark gives us a FAT12 floppy disk image and asks us to recover some deleted information.  We can mount it on our own file system into a folder named retro using

```
$ sudo mount floppy.img retro -t vfat -o loop
```

Inside we find a folder named qb45 with some MS-DOS executables.

<img src="../images/RetroRecoveryMount.png"
		alt="Mount File System"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/RetroRecoveryQB45Contents.png"
		alt="QB45 Contents"
		style="display: block; margin: 0 auto"/>
		
We're asked to look for hidden files. We can use [testdisk](https://www.cgsecurity.org/wiki/TestDisk) for this. 

```
$ testdisk floppy.img
```

<img src="../images/RetroRecoveryTestDisk.png"
		alt="TestDisk"
		style="display: block; margin: 0 auto"/>
		
I selected None for the partition table type, then Boot, then Rebuild BS and finally, List. This showed me all files on the system, includeing deleted ones.

<img src="../images/RetroRecoveryDeletedFiles.png"
		alt="Deleted Files"
		style="display: block; margin: 0 auto"/>
		
After selecting the two deleted files, I copied them and selected the directory to save them in.

all_i-want_for_christmas.bas is an ASCII text file with a QBasic program.  Opening it, we see some interesting data online 211

<img src="../images/RetroRecoveryAllIWant.png"
		alt="QBasic File"
		style="display: block; margin: 0 auto"/>

It appears to be a base64 encoded message.  Decoding it gives us our flag for this challenge.
		
<img src="../images/RetroRecoveryDecoded.png"
		alt="Decoded"
		style="display: block; margin: 0 auto"/>

As a bonus, we can run the program with [DOSBox](https://www.dosbox.com/).  Just drag the folder with your files onto the shortcut and it mounts the folder inside the emulater.  Pulling up QB.EXE, we can load the .bas files and run them.  

<img src="../images/RetroRecoveryStartrek.png"
		alt="Startrek"
		style="display: block; margin: 0 auto"/>
		
<h4 style="text-align: left;"><a href="../ACTI/Owner.md" style="text-decoration: none; color: red"</a><< Owner</h4><h4 style="text-align: right;"><a href="MailDetective.md" style="text-decoration: none; color: green"</a>Mail Detective >></h4>