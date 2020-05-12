stancecoke edited this page on 21 Mar · 27 revisions

You have to buy a [STLink-V2](https://github.com/OpenSource-EBike-firmware/TSDZ2_wiki/wiki/Flash-the-firmware-on-TSDZ2) or clone, to flash the firmware to the motor. See the [main wiki page](https://github.com/OpenSource-EBike-firmware/TSDZ2_wiki/wiki/Flash-the-firmware-on-TSDZ2) how to wire the STLink to the motor connector. Keep the wires as short as possible.

A few steps are required to set up the software on a Windows computer. But they should also be feasible for inexperienced computer users :-).  

1. download and install [Java Runtime Environment](https://java.com/de/download/)  

2. download [SDCC](https://sourceforge.net/projects/sdcc/files/latest/download) and install either the "full version" or at least the version with the "include" and "stm8 libraries" (they are required to compile all ".c" files from the "src/controller" directory and to link the output ".rel" files into a "main.ihx" file).   Make sure, that the checkbox for setting the path is activated.  

3. download and install [ST Visual Development](http://www.st.com/en/development-tools/stvd-stm8.html). Install it directly to C:\ , not to the default folder. The file _STVP_CmdLine.exe_ must be located in _C:\STMicroelectronics\st_toolset\stvp_.  Alternatively you can set the correct path in the file _TSDZ2-Smart-EBike/src/controller/flash.bat_

4. download or clone the [Github repository](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1) and unpack in directly to C:\

5. Start the Java GUI by double-click on _JavaConfigurator.jar_ in the extracted folder.

6. See the parameter configuration guide in the [manuals folder](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/tree/master/manuals).
The red texts refer to the use of the GUI configurator.

7. adjust your personal settings in the GUI and click the _Compile & Flash_ button. You can simply click on the list items on the right to restore former settings.

8. optional for brave people who want to add more features themselves: Download [Eclipse for C++](https://www.eclipse.org/downloads/packages) Developers and unzip it to the desired location. There is no installer here, just double-click on eclipse.exe and import the repo as new C project.

For detailed information read the operation manuals in the [manuals folder](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/tree/master/manuals).

Forum discussions:  
[German](https://www.pedelecforum.de/forum/index.php?threads/software-f%C3%BCr-tsdz2-sfm-du-250-350-mittelmotor-umbausatz.50939/)  
[English](https://endless-sphere.com/forums/viewtopic.php?f=30&t=98281)  
[Italian](http://www.jobike.it/forum/topic.asp?TOPIC_ID=76426)  
[Spanish](https://ashthinkings.blogspot.com/)


![GUI Basic Settings](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/blob/master/tools/Java_Configurator_Source/layout/JavaConfigurator-1.jpg)
![GUI Assistance Settings](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/blob/master/tools/Java_Configurator_Source/layout/JavaConfigurator-2.jpg)
![GUI Advanced Settings](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1/blob/master/tools/Java_Configurator_Source/layout/JavaConfigurator-3.jpg)
