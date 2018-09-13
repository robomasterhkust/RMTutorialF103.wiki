## Tested on Windows 10
##### *make sure that you have java 32-bit version installed first, if not download and install the x86 setup file [here](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
1. Clone or download and unzip this repository to your favorite folder
1. install the ST-Link driver by running stlinkDriver/en.stsw-link009/dpinst_amd64.exe inside this repository. 
1. Head to https://sourceforge.net/projects/chibios/files/ChibiStudio/, download and unzip ChibiStudio_PreviewXXX.zip to your C:\\, if not, you have to modify all the directory in the .bat file.
2. Run the provided Eclipse IDE through the "Chibi Studio GCC 7.0" shortcut.
3. Right click on toy Project Explorer -> Import.. -> choose "C/C++" then "Existing Code as Makefile Project"
4. In the "Existing Code Location" session, choose the folder of this repository. No need to choose for "Toolchain for Indexer Settings"
5. You can now compile the code by selecting the imported project ("RMInternalF103DevBoard") in your "Project Explorer", then click the hammer button on the top toolbar (or right click->Build Project) to build the project.
#### support for ST-link flashing and debugging is configured for eclipse and VSCode, setting up or other debuggers are not stated here
##### * in some cases the ${project_loc} variable is not interpreted by eclipse well, go to "Run"->"External tools"-> "External tools configuration", change the ${project_loc} to the path of your cloned repository. 
1. Open the Debug perspective in Eclipse, located at Window->Open Perspective-> ...
11. To Flash with ST-Link, connect the all the devices, run "Run"->"External Tools"->"Flash with OpenOCD with STLink"
11. To Debug with ST-Link, connect the all the devices, run "Run"->"External Tools"->"Debug with OpenOCD with STLink", do this after flashing
12. Setup openocd debug in eclipse: go to Run-> Debug Configurations
then ...(TBD) 
##### * you might need to do a hardware reset (pressing the reset button) to the board before and after flashing or debugging to make things work, pay attention to the output terminal.
##### * in eclipse the openocd and gdb server may still be running after finishing your work, check the "Debug" tab in the debug perspective
##### * you can do the setup with other IDEs or editors but these will not be covered here