### Setup process for Fly E3 Pro V3.0 RepRapFirmare (RRF) 3.5.0 and Onwards
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_**Note: To open the websites shown below in a new tab in your browser use the middle mouse button instead of the left.**_  

Additional help for RRF on the Fly E3 Pro v3 and RRF is available from Team Gloomy and general Duet 3D forum has a wealth of information on RRF.  See [getting support on the Team Gloomy Wiki](https://teamgloomy.github.io/support.html)

There are also videos which, although dated and do not exactly match the current process, have useful insights.


[Mellow 3D](https://youtu.be/C30FYN1qxyc?si=SUe-VbWj-v-vDIg4)  
[Team Gloomy](https://youtu.be/d9TpCkp6qHQ?si=KH-akil8po1uRdMV)   
[Teaching Tech](https://youtu.be/TAT532vIVzU?si=vEi8Pj4hK_bBLj4P)  


Review the [Getting Started page](https://teamgloomy.github.io/getting_started.html), There are essentially five "firmware" elements required:

1. Motion control firmware for the STM microcontroller - the firmware.bin file specific to the Fly E3 Pro v3  
1. Communication firmware for the ESP 32 microcontroller - the WiFiModule_esp32.bin file  
1. Webpage firmware to interface to the Fly board - the DuetWebControl-SD.zip folder  
1. A series of text files containing RRF gcodes which configure various aspects of the RRF to support the Core-R-&theta; functionality - the .g files 
1. A text file that configures the Team Gloomy port of RRF for the Fly E3 Pro v3 board


Items 4 and 5 are collectively referred to as the reprap firmware config and are sourced from the Core-R-&theta; repository rather then generated from the Team Gloomy configuration tool.  
It is important to become familiar with the .g files in order to understand, troubleshoot, tune and customize your printer.  The [Duet3D Gcode Directory](https://docs.duet3d.com/en/User_manual/Reference/Gcodes) is an invaluable resource!  
 
To turn the Fly board into a Core-R-$\Theta$ printer controller we need to work through a few steps: 
1. Find and download the files 
1. Assemble items 1 -5 into a directory with a specific structure
1. Format a micro SD card of 32GB or less to a FAT file format
1. Load the contents of the directory onto the SD card
1. Physically setup the Fly board with jumpers
1. Flash firmware to the Fly board with a serial terminal
1. Configure the WiFi connection

Note Steps 1 and 2 can be bypassed by downloading the contents of SD Card Fly E3 Pro v3 Core-R-Theta v0 folder from the repository. However it is a useful exercise to perform these steps yourself to aid understanding what makes your printer tick.

&nbsp;Gather the following components:  
&nbsp;&nbsp;Mainboard  
&nbsp;&nbsp;USB C Cable  
&nbsp;&nbsp;Power Source  
&nbsp;&nbsp;micro SD card - see bill of materials for requirements

&nbsp;As well as the hardware, SD card format software ([SD Memory Card Memory Formatter](https://www.sdcard.org/downloads/formatter/) recommended) and terminal software ([Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/) recommended) will be required. 

There is also a handy [Serial Port Notifier](https://helmpcb.com/software/serial-port-monitor) tool which will let you know if the Fly board is recognized by your PC and which serial port it is on without having to navigate to the Device Manager.
 

### Step 1
Create a directory to collect everything - for these instructions we are going to use __My Folder for Core-R-Theta-4-Axis-Printer Files__ plonked right on the C drive root.


__Jumper Placement__  
We first need to understand how the axis Drive Numbers (an element of RRFfirmware) are related to the X, Y, Z, E0 and E1 ___drive connections and labelling___ on the Fly E3 v3 board (a design choice of Team Gloomy).  
&nbsp; Navigate to the [Team Gloomy Pin Names Wiki page](https://teamgloomy.github.io/fly_e3_pro_pins_3_5.html)

 
![Team Gloomy Pin Names](https://github.com/user-attachments/assets/5e0d8ffa-60df-4885-9661-d5457d2ecf7b)



Now we need to see how the ___RRFfirmware___ has been ___configured___ for the ___Core-R-&theta; printer___ (a design choice of jyjblrd) in order to see how the Drive Numbers are related to the C, Z, X and B axes used by the Core-R-Theta and its extruder as well as how the endstops and fans are setup.  The configuration is defined by the .g text files in the sys folder in the SD Card directory we just made and can also be found in the reprap firmware config folder in the github repository.

In __to4axis.g__ find M584  
`M584 C0 Z4 X1 B2 E3 S0                                                    ; set drive mapping 4 axis.`  


Also in to4axis.g look for   
`; Endstops`  
`M574 X2 S3                                                              ; configure sensorless endstop for high end on X`    
`M574 B1 S3                                                              ; configure sensorless endstop for low end on B`    
`M574 Z1 S2                                                              ; configure Z-probe endstop for low end on Z`     
This tells us which drives require jumpers on the Diag pins for sensorless homing.

In __config.g__ we find the fan configuration:  
`; Fans`  
`M950 F0 C"fan1"                                            ; create fan 0 on pin fan0 and set its frequency`    
`M106 P0 S0 H0 T50                                          ; set fan 0 value. Thermostatic control is turned on`    
  
`M950 F1 C"!PA_7" Q50                                     ; create fan 1 on pin PA_0`    
So Fan0 is the hotend fan and Fan1 is the part cooling fan.  

Noting that, as the B-axis is driven from a single motor, the Z2 labelled pins on the board need jumpers, the board setup can be summarized as shown below:  
(a pdf version is available from the repository - Board Setup Fly E3 Pro v3 Core-R-Theta v0 jyjblrd Original.pdf)
![Board Setup Fly E3 Pro v3 CRT v0](https://github.com/user-attachments/assets/d60a5a30-7a0f-434e-acfb-ab24ec2fcf65)
 


