NBrouard edited this page on 14 Feb · 2 revisions

You have to buy a [STLink-V2](https://github.com/OpenSource-EBike-firmware/TSDZ2_wiki/wiki/Flash-the-firmware-on-TSDZ2) or clone, to flash the firmware to the motor. See the [main wiki page](https://github.com/OpenSource-EBike-firmware/TSDZ2_wiki/wiki/Flash-the-firmware-on-TSDZ2) on how to wire the STLink to the motor connector. Keep the wires from the STLink V2 to the 6-pin male connector (speed sensor) as short as possible. If you a longer distance from your computer to the bike, use an USB extension cable (it can be very very long).

A few steps are required to set up the software on a Unix computer with some differences between OS/X and Linux. But they should also be feasible for inexperienced computer users :-).  

1. Java is usually installed on Linux and OS/X

2. Installed [SDCC](https://sourceforge.net/projects/sdcc/files/latest/download) either using homebrew on OS/X (brew install sdcc) or from the sources. SDCC (a Small Device C Compiler) is required to compile all ".c" files from the "src/controller" directory and to link the output ".rel" files into a "main.ihx" file. This is the unique file which will be flashed to the motor controller. No need to flash the stock LCD monitor (VLCD5, VLCD6, XH18). 

3. Instead of [ST Visual Development](http://www.st.com/en/development-tools/stvd-stm8.html) which is available only on Windows, install [stm8flash](https://github.com/vdudouyt/stm8flash). It is currently not on homebrew but easy to install with the standard procedure (./configure && make && sudo make install).  

4. download or clone the [Github repository](https://github.com/stancecoke/TSDZ2-Smart-EBike) in some chosen directory. Copy the shell scripts compile_20.sh, edit_advanced.sh which have been adapted from the Windows .bat scripts (to be upload on github (13February 2020). You will find the source of the JavaConfigurator in the sub-directory ./tools/Java_Configurator_Source. It should be patched to run on Unix (and will work on Windows too) (not done yet).

5. Before sending your new firmware to the TSDZ2 controller, you might be interested in testing your STMLINK-V2 connection and wiring cable with your TSDZ2 motor.  The idea is to transfer the original firmware and save it on your hard disk. The battery should be disconnected. On a Terminal window, go to the src/controller directory and type the command: 'stm8flash -c stlinkv2 -p stm8s105?6 -r TSDZ_orig.bin'. It takes a few seconds to be flashed. If it works, you can restore back the original firmware with the command 'stm8flash -c stlinkv2 -p stm8s105?6 -w TSDZ_orig.bin' (a simple '-w' instead of '-r'). 
I DON'T KNOW IF BY RESTORING THE ORIGINAL FIRMWARE YOU BROKE THE WARRANTY!
If you want to backup all three firmwares, Option, Data and Eeprom, just do 'make backupall' and 'make restoreall'. You may have an error for the eeprom (too many tries) but it doesn't matter.

6. Now, you know that the transfer between your computer and the motor controller is working. You can now play with configurator and build a new firmware. On the root directory of the locally cloned repository, you can find the file JavaConfigurator.jar and either double-click on it or use the standard command line (java -jar JavaConfigurator.jar &) . You MUST adjust the settings which correspond to your TSDZ2 motor, voltage, maximum speed (limited to 25km/h in a city of the EU) etc. The _Compile & Flash_ button will do three different things. It will create a (1) config.h file, (2) compile and create a main.ihx file and (3) flash the main.ihx to your motor controller. If your java configurator has not been patched to work on OS/X and Linux, only steps (1) and (2) will be done by clicking on the Compile & flash button of the configurator and you will get errors from the useless Windows .bat scripts.  But it doesn't matter, just type 'make flash' or 'stm8flash -c stlinkv2 -p stm8s105?6 -w main.ihx' and it will flash the new 'main.ihx'
> Determine FLASH area
> Due to its file extension (or lack thereof), "main.ihx" is considered as INTEL HEX format!
> 29380 bytes at 0x8000... OK
> Bytes written: 29380 

The advantage of the configurator is that you can simply click on the list items on the right to restore former settings. If your cloned repository has been patched for OS/X and Linux, the third step will work. And, in order to mimic the process on a Windows computer, the compile_20.sh procedure opens a Terminal using either the Terminal App on OS/X or the gnome-terminal on Linux. If the process doesn't work look at the tmp/tmp-${DATE}.sh script and change it for your terminal command app (there are many on Linux).

7. To edit the advanced settings, click on the advanced settings button, do the necessary changes in the texteditor, save your changes, then click _Compile & Flash_ to bring the changes to your bike (the advanced.h include file will be changed).
Hopefully someone [adds the advanced settings](https://endless-sphere.com/forums/viewtopic.php?f=30&t=98281&start=750#p1527683) to the GUI, some day ;-)

8. Optional for brave people who want to add more features themselves, the development is done under a special version of Eclipse, see [https://opensourceebikefirmware.bitbucket.io/FLEXIBLE_OPENSOURCE_FIRMWARE.html](Casainho development site). You also need to install OpenOCD software to debug.

For detailed information read the manuals in the [manuals folder](https://github.com/stancecoke/TSDZ2-Smart-EBike/tree/master/manuals).

Forum discussions:  
[French: Programmation du contrôleur Moteur Tongsheng TSDZ2](https://cyclurba.fr/forum/651897/programmation-contrnileur-moteur-tongcheng-tsdz2.html)  
[German](https://www.pedelecforum.de/forum/index.php?threads/software-f%C3%BCr-tsdz2-sfm-du-250-350-mittelmotor-umbausatz.50939/)  
[English](https://endless-sphere.com/forums/viewtopic.php?f=30&t=98281)  
[Italian](http://www.jobike.it/forum/topic.asp?TOPIC_ID=76426)  
[Spanish](https://ashthinkings.blogspot.com/)

![GUI Basic Settings](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/blob/master/tools/Java_Configurator_Source/layout/JavaConfigurator-1.jpg)
![GUI Assistance Settings](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/blob/master/tools/Java_Configurator_Source/layout/JavaConfigurator-2.jpg)
![GUI Advanced Settings](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/blob/master/tools/Java_Configurator_Source/layout/JavaConfigurator-3.jpg)