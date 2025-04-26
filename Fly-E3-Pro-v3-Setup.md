### Setup process for Fly E3 Pro V3.0 RepRapFirmare (RRF) 3.5.0 and Onwards
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_**Note: To open the websites shown below in a new tab in your browser use the middle mouse button instead of the left.**_  

These instructions will hopefully lead you to success even if you have never accessed something from GitHub before!

Additional help on the Fly E3 Pro v3 and RepRap Firmware (RRF) is available from [Team Gloomy](https://teamgloomy.github.io/support.html) and Duet [3D Forum](https://forum.duet3d.com/) has a wealth of RFF information.

There are also videos which, although dated and do not exactly match the current process, have useful insights.

[Mellow 3D](https://youtu.be/C30FYN1qxyc?si=SUe-VbWj-v-vDIg4)  
[Team Gloomy](https://youtu.be/d9TpCkp6qHQ?si=KH-akil8po1uRdMV) - includes Duet Web Control (DWC) overwiew  
[Teaching Tech](https://youtu.be/TAT532vIVzU?si=vEi8Pj4hK_bBLj4P) - discusses challenges and approaches to sensorless homing 


Review the [Getting Started page](https://teamgloomy.github.io/getting_started.html), There are essentially five "firmware" elements required:

1. Motion control firmware for the STM microcontroller - the firmware.bin file specific to the Fly E3 Pro v3  
1. Communication firmware for the ESP 32 microcontroller - the WiFiModule_esp32.bin file  
1. Webpage firmware to interface to the Fly board - the DuetWebControl-SD.zip folder  
1. A series of text files containing RRF gcodes which configure various aspects of the RRF to support the Core-R-&theta; functionality - the .g files 
1. A text file that configures the Team Gloomy port of RRF for the Fly E3 Pro v3 board


Items 4 and 5 are collectively referred to as the reprap firmware config and are sourced from the Core-R-&theta; repository rather then generated from the Team Gloomy configuration tool.  
It is important to become familiar with the .g files in order to understand, troubleshoot, tune and customize your printer.  The [Duet3D Gcode Directory](https://docs.duet3d.com/en/User_manual/Reference/Gcodes) is an invaluable resource!  
 
To turn the Fly board into a Core-R-&theta; printer controller we need to complete a few tasks: 
1. Find and download the files 
1. Assemble items 1 -5 into a directory with a specific structure
1. Format a micro SD card of 32GB or less to a FAT file format
1. Load the contents of the directory onto the SD card
1. Physically setup the Fly board with jumpers
1. Flash firmware to the Fly board with a serial terminal
1. Configure the WiFi connection

Note: Items 1 and 2 can be bypassed by downloading the contents of SD Card Fly E3 Pro v3 Core-R-Theta v0 folder from the repository. However it is a useful exercise to work through these yourself to aid in understanding what makes your printer tick.

&nbsp;Gather the following components:  
&nbsp;&nbsp;Mainboard  
&nbsp;&nbsp;USB C Cable  
&nbsp;&nbsp;Power Source  
&nbsp;&nbsp;micro SD card - see bill of materials for requirements

&nbsp;As well as the hardware, SD card format software ([SD Memory Card Memory Formatter](https://www.sdcard.org/downloads/formatter/) recommended) and terminal software ([Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/) recommended) will be required. 

There is also a handy [Serial Port Notifier](https://helmpcb.com/software/serial-port-monitor) tool which will let you know if the Fly board is recognized by your PC and which serial port it is on without having to navigate to the Device Manager.
 

### Step 1 - Get files from the Core-R-Theta-4-Axis-Printer GitHub repository
As we need some information from the reprap system config files in order to know how to setup jumpers on the Fly board we will start with those.

Create a directory to collect everything - for these instructions we are going to use __My Folder for Core-R-Theta-4-Axis-Printer Files__ plonked right on the C drive root.  
![00 My Folder for on C Root Annotated](https://github.com/user-attachments/assets/6251af6b-dd38-4bc9-af91-01b18552034e)  



Navigate from the Wiki to the repository main page (if you middle click you can keep the Wiki tab open)
![01 Oldnslow Repository Navigate to Main Page from Wiki Annotated](https://github.com/user-attachments/assets/ad8e4d48-c0ae-4711-9e4c-c125c4968f5e)



You should find yourself here and can click the Wiki icon to go back
![02 Oldnslow Repository Main Annotated](https://github.com/user-attachments/assets/07ec5458-8e0d-42bd-b921-9c865de927c8)

The easiest way to get the files is to download the whole repository as a ZIP file by left clicking the green Code Button
![03 Oldnslow Repository Code Annotated](https://github.com/user-attachments/assets/82d70c11-8306-4594-938f-cefc9777ab20)



We can now click Download ZIP and for these instructions we will download the ZIP to our download directory
![04 Repository Download Zip to Download Folder File Explorer Annotated](https://github.com/user-attachments/assets/facdf64b-3e3f-43fe-b6d3-9e89547b729b)



Navigate to the downloaded repository ZIP file and click Extract All
![06 Repository Select Zip File to Extract Explorer Annotate](https://github.com/user-attachments/assets/7477ae0d-2562-4487-bf57-bea98aceccd3)



Click Browse to select a destination folder
![07 Repository Extract Browse Annotated](https://github.com/user-attachments/assets/d4860298-935d-4374-bf4c-4db63d8496ff)

and navigate to My Folder for Core-R-Theta-4-Axis-Printer Files, select it and click Select Folder
![08 Repository Extract Select Folder Annotated](https://github.com/user-attachments/assets/f57db812-a8d4-4313-9f64-83ce1b3967a9)



Click Extract to transfer the repository to My Folder for Core-R-Theta-4-Axis-Printer Files
![09 Repository Extract Annotated](https://github.com/user-attachments/assets/e4a074e7-56b3-41c9-a74e-db9a5e686a01)



Open extracted folder to verify that files were successfully extracted - should look something like this
![10 Repository Open Extracted Folder to Confirm Files Annotated](https://github.com/user-attachments/assets/0cdbc70d-e097-4119-a5d9-de482ce7160c)




### Step 2 - Begin assembling the files required for the Fly board SD Card - starting with the ___reprap firmware config___ files
First navigate back to My Folder for Core-R-Theta-4-Axis-Printer Files directory
![01 SD Card Select My Folder Annotated](https://github.com/user-attachments/assets/7eedfdd8-f1e8-4223-9890-8b232b3998c6)  



Then create a new folder in this directory named __SD Folder__
![02 SD Card Create SD Card Folder Annotated](https://github.com/user-attachments/assets/275db12b-a15d-4e97-b59f-968a39718a35)



Select the reprap firmware config folder from the My Folder for Core-R-Theta-4-Axis-Printer Files and copy it into the SD Folder
![03 SD Card Copy reprap firmware config to SD Card Folder  Annotatedpng](https://github.com/user-attachments/assets/069cdaaf-e333-43ff-8a89-7ed44a61dcfe)




Now, ___in the SD Card Folder___, select the reprap firmware config folder, right click and rename it to __sys__
![04 SD Card Rename reprap firmware config to sys](https://github.com/user-attachments/assets/7ecd6ded-f2d3-4907-a14b-533422ee6afe)



Finally, open the sys folder to verify contents which should look something like this:
![05 SD Card Verify Contents of sys Folder to sys Annotated](https://github.com/user-attachments/assets/506fbde3-4cee-4e93-aa29-c4a4c6558a0c)


### Step 3 Install Jumpers, Heat Sinks, Fan Mosfets and Antenna on Fly E3 Pro v3 Antenna Board  

See the Team Gloomy [Fly-E3-Pro-v3 General Information](https://teamgloomy.github.io/fly_e3_pro_v3_general_3_5.html) page for information pertaining to this step.  In particular note the need for jumpers on the Z2 labelled drive for single motor applications and the use of jumpers on the Diag pins of axis which will have sensorless homing.

We first need to understand how the axis Driver Numbers generically used by RRF are physically related to the X, Y, Z, E0 and E1 ___stepper motor driver connections and labelling___ on the Fly E3 v3 board (a design choice of Team Gloomy).  Which we can see by navigating to the [Team Gloomy Pin Names Wiki page](https://teamgloomy.github.io/fly_e3_pro_pins_3_5.html).
 
![Team Gloomy Pin Names Annotated](https://github.com/user-attachments/assets/bd682659-9349-4ad3-8958-af5a842d322f)



Now we need to see how the ___RRF___ has been ___configured___ for the ___Core-R-&theta; printer___ (a design choice of jyjblrd) in order to see how the Driver Numbers are related to the C, Z, X and B axes used by the Core-R-Theta and its extruder as well as how the endstops and fans are setup.  The configuration is defined by the .g text files in the sys folder in the SD Card directory we just made and can also be found in the reprap firmware config folder in the github repository.


In the SD Card **sys** folder, locate the to4axes.g and config.g files
![01 SD Card to4axis and config annotated](https://github.com/user-attachments/assets/864318f3-5f00-4aeb-b454-d18057e876ae)



Open __to4axis.g__  in any text editor and find [M584](https://docs.duet3d.com/User_manual/Reference/Gcodes#m584-set-drive-mapping) to see the drive mapping.

 
`M584 C0 Z4 X1 B2 E3 S0                                                    ; set drive mapping 4 axis.`  


Also in to4axis.g look for [M574](https://docs.duet3d.com/User_manual/Reference/Gcodes#m574-set-endstop-configuration) to see how the endstops are configured.

 
`; Endstops`  
`M574 X2 S3                                                              ; configure sensorless endstop for high end on X`    
`M574 B1 S3                                                              ; configure sensorless endstop for low end on B`    
`M574 Z1 S2                                                              ; configure Z-probe endstop for low end on Z`     
This tells us which drives require jumpers on the Diag pins for sensorless homing.

In __config.g__ we find the [M950](https://docs.duet3d.com/User_manual/Reference/Gcodes#m950-create-heater-fan-spindle-led-strip-or-gpioservo-pin) and [M106](https://docs.duet3d.com/User_manual/Reference/Gcodes#m106-fan-on) gcodes which define the fan configuration:  
`; Fans`  
`M950 F0 C"fan1"                                            ; create fan 0 on pin fan0 and set its frequency`    
`M106 P0 S0 H0 T50                                          ; set fan 0 value. Thermostatic control is turned on`    
  
`M950 F1 C"!PA_7" Q50                                     ; create fan 1 on pin PA_0`    
So Fan0 is the hotend fan and Fan1 is the part cooling fan.  

Noting that, as the B-axis is driven from a single motor, the Z2 labelled pins on the board need jumpers, the board setup can be summarized as shown below:  
(a [pdf version is available from the repository](https://github.com/oldnslow/Core-R-Theta-4-Axis-Printer-oldnslow-FreeCAD-Variations/blob/main/Board%20Setup%20Fly%20E3%20Pro%20v3%20Core-R-Theta%20v0%20jyjblrd%20Original.pdf)).



![Board Setup Fly E3 Pro v3 CRT v0](https://github.com/user-attachments/assets/d60a5a30-7a0f-434e-acfb-ab24ec2fcf65)
 


Install jumpers, stepper motor driver heat sinks and fan mosfets (orientation does not matter) as shown below:
![04 Fly E3 Pro v3 Jumpers Heat Sinks and MosFet Annotated](https://github.com/user-attachments/assets/e7cd9d21-e76d-4e55-927e-1e4db68309bf)



and finally the antenna
![05 Fly E3 Pro v3 Antenna](https://github.com/user-attachments/assets/d858a1f4-dfa5-42c8-b562-b37d5a4f7965)



### Step 4 Obtain the Team Gloomy RRF firmware for the Fly board

There are many roamable roads on the way to Rome, the road presented below attempts to follow the [Team Gloomy Wiki](https://teamgloomy.github.io/index.html).  Note that, as we build up the SD Card, the RRF motion control firmware will wind up in a file called firmware.bin ___on the SD card root___ and the ESP32 Wifi firmware will be a file called WiFiModule_esp32.bin in a ___directory called firmware___ on the SD Card root.  Finally the DuetWebControl firmware files go into a directory called www on the SD Card root. 


Navigate to the [Connecting a Fly-E3-Pro-v3 via WiFi in RRF 3.5.0 Onwards](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi_3_5.html) page on the Team Gloomy Wiki.


Under ___Downloading the board firmware___, click the latest stable firmware files link


![01 Team Gloomy Connecting a Fly-E3-Pro-v3 via WiFi Annotated](https://github.com/user-attachments/assets/5180d4f8-6ba0-4b47-b812-203bb9b47c5e)

Open the ___mainboard___ directory


![02 Gloomy Andy RRFBuild Releases Mainboard Annotated](https://github.com/user-attachments/assets/e4730631-b4ec-4d61-adb9-86da2945f138)


Open the ___fly___ directory


![03 Gloomy Andy RRFBuild Releases Fly Annotated](https://github.com/user-attachments/assets/7ac97329-0dd7-4d48-b26d-8609fe7c7b41)


Open the ___firmware_e3pro3_f4.bin___ file

![04 Gloomy Andy RRFBuild Releases E3 Pro v3 Annotated](https://github.com/user-attachments/assets/3304a974-a3dd-4042-af88-d0cd0ae1f01c)



Click the Download icon

![05 Gloomy Andy RRFBuild Releases File E3 Pro v3 Annotated](https://github.com/user-attachments/assets/b13e41c4-326d-45a2-a189-f0c92010050d)


Navigate to C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card and __rename__ firmware_e3pro3_f4.bin to ___firmware.bin___ and click __Save__ to download.


![06 Rename and Download firmware bin to SD Card Root Annotated](https://github.com/user-attachments/assets/0d58eb5e-bcd2-4ea6-bf55-f60f943bb31d)


Navigate to the SD Card folder directory root (C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card) and confirm firmware.bin is present on the directory root

![07 Confirm SD Card firmware bin Annotated](https://github.com/user-attachments/assets/93331811-7acb-438e-8171-7ef65c064d10)




### Step 5 Obtain the Team Gloomy WiFi firmware for the Fly board

Navigate to the SD Card root directory __C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card__ and create a directory called ___firmware___

![08 Create firmware Directory on SD Card Annotated](https://github.com/user-attachments/assets/d63815c2-28a7-4153-95b7-924466ac9d36)
 

Navigate to the [Connecting a Fly-E3-Pro-v3 via WiFi in RRF 3.5.0 Onwards](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi_3_5.html) page on the Team Gloomy Wiki.

Under ___WiFi firmware preparation___, click the latest stable firmware files link


![09 Gloomy Andy RRFBuild Releases WiF Annotated](https://github.com/user-attachments/assets/4c8e6139-2857-4298-8e8b-6a1ac34a5eef)



Open the WiFi directory

![10 Gloomy Andy RRFBuild Releases WiFi Annotated](https://github.com/user-attachments/assets/9ed6758e-2bd9-4fc1-bad5-989d5537f52e)


Open the ___WiFiModule_esp32.bin___ file.


![11 Gloomy Andy RRFBuild Releases ESP32 Annotated](https://github.com/user-attachments/assets/e0b9a48e-a497-4521-aa98-835cd0409bc5)



Click the Download icon

![12 Gloomy Andy RRFBuild Releases File ESP32 Annotated bin](https://github.com/user-attachments/assets/ccac6933-c528-45a3-9f38-529a69f5a526)



Navigate to the firmware folder in SD Card directory (C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card\firmware) and click __Save__ to download.

![13 Nav and Down WiFiModule_esp32 bin Annotated](https://github.com/user-attachments/assets/1fe4adc6-b0a3-405b-a6cc-56f377169353)


Navigate to the firmware folder in SD Card directory (C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card\firmware) and confirm WiFiModule_esp32.bin is present in the firmware folder

![14 Confirm SD Card firmware folder WiFiModule_esp32 bin Annotated](https://github.com/user-attachments/assets/bf246390-58be-42ea-b599-fe144b14efad)



### Step 6 Obtain the Duet Web Control firmware for the Fly board

Navigate to the SD Card root directory __C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card__ and create a directory called ___www___



![15 Create www Directory on SD Card Annotated](https://github.com/user-attachments/assets/4e5ba38d-7f8c-456b-b92f-1c5c9367be24)




Navigate to the [Connecting a Fly-E3-Pro-v3 via WiFi in RRF 3.5.0 Onwards](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi_3_5.html) page on the Team Gloomy Wiki.

Under ___DWC (DuetWebControl)___, click the The correct version of DWC should be downloaded from link

![16 Team Gloomy Connecting a Fly-E3-Pro-v3 via WiFi Annotated](https://github.com/user-attachments/assets/a436fb0e-6306-4528-bd78-028447561962)



You should arrive at the Duet 3D DuetWebControl releases page.  No we __do not__ want a Pre-Release!

![17 Duet3D DuetWebControl Releases All Annotated](https://github.com/user-attachments/assets/d4a3913d-0f7e-40e0-a3ff-88fbaadfdbb4)



Scroll down until you find the ___Latest___ release version that matches the __firmware_e3pro3_f4.bin__ version that you just downloaded and Click __Latest__


![18 Duet3D DuetWebControl Releases Latest Annotated](https://github.com/user-attachments/assets/ea2ad254-bd64-4e26-ac27-6d7e10feb024)



Open the ___DuetWebControl-SD.zip___ file, navigate to the Downloads folder and click Save to download.


![19 Download DuetWebContro-SD zip to Download Directory Annotated](https://github.com/user-attachments/assets/a3243ce3-9e16-4a21-9ebb-16452e9d3bd8)



Navigate to the Downloads folder, select ___DuetWebControl-SD.zip___ and click __Extract All__ 

![20 Navigate to Downloads to Extract Annotated](https://github.com/user-attachments/assets/49397a56-ba9e-4c7e-8f52-62a6dfbd83a7)


Click __Browse__ 

![21 Browse in Extract Annotated](https://github.com/user-attachments/assets/a02a1ed8-4003-48da-aecc-f87337f16d45)


Navigate to the ___www___ folder in the SD Card folder (C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card\www) and click ___Select Folder___

![22 Browse to SD Card www and Select Annotated](https://github.com/user-attachments/assets/898bffe9-57e2-4348-bc94-5a355aeea1b7)



Click __Extract__

![23 Extract DuetWebControl-SD zip to SD Card www Directory Annotated](https://github.com/user-attachments/assets/b840f8d0-db14-411c-819c-ddaa137b803a)




Navigate to the __www__ folder in SD Card directory (C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card\www) and the contents should be as follows

![24 Confirm www Directory Annotated](https://github.com/user-attachments/assets/0f95d12b-a225-40e2-ade7-18c89eacd55b)





### Step 7 Complete the SD Card


Create these folders in the root of the SD Card folder (C:\My Folder for Core-R-Theta-4-Axis-Printer Files\SD Card); ___filaments___; ___gcodes___ and; ___macros___ 

![01 Filaments Gcodes Macros on Root Ann](https://github.com/user-attachments/assets/627a6d55-21a8-4e9e-ac12-b9d5755c3a54)


Mount a [suitable micro SD Card](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi_3_5.html#sd-card-specification) on your computer.

Run your SD Card formatting application.  Do not use the default Windows application, SD Card Formatter from the SD Association is strongly recommended and is available to [download here](https://www.sdcard.org/downloads/formatter/).  [Formatting specifications are available from Team Gloomy here](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi_3_5.html#formatting) - essentially &le;32 GB and FAT file format.

For these instructions, an 8 GB card is formatted.  Be sure to select the ___Ovewrite Format___ and note that the ___CHS format size adjustment___ option is only available for SD cards of 8 GB and under.  Enter a suitable __Volume label__ for your printer in this example CRT for Core-R-&theta;, FE3V3 Fly E3 Pro v3 and -2 for the second copy.

![02 Format 8GB w CHS Ann](https://github.com/user-attachments/assets/848d839e-89a4-4cf1-bdfe-724563c41cf7)

A successful completion message looks like this and having a spare card or two on hand is recommended.

![03 Format 8GB w CHS Success Ann](https://github.com/user-attachments/assets/fcef9863-eabc-4b64-ae21-5d7c7cdebd1c)



Copy the ___contents___ of the SD Card folder to your newly formatted micro SD Card.

![04 Files to Copy from SD Card Directory Ann](https://github.com/user-attachments/assets/f2a5cfaa-97af-4f26-936b-49f545cba0da)


Navigate to the SD Card and confirm that firmware is present.

![05 Confirm Files on Micro SD Card Ann](https://github.com/user-attachments/assets/ba792968-5d46-44dd-8488-d0ee945bc225)







### Step 8 Connect to the Fly board


### Step 9 Flash firmware to the Fly board


### Step 10 Setup the Wifi



