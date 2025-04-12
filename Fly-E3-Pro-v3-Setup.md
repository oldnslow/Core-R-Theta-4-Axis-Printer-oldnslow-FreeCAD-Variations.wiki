### Process Overview for Fly E3 Pro V3.0 RepRapFirmare (RRF) 3.5.0 and Onwards
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_**Note: To open the websites shown below in a new tab in your browser use the middle mouse button instead of the left.**_  


&nbsp;Detailed instructions will be followed from the [Team Gloomy GitHub Wiki](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi.html) and other sites as indicated below.
&nbsp;Gather the following components:  
&nbsp;&nbsp;Mainboard  
&nbsp;&nbsp;USB C Cable  
&nbsp;&nbsp;Power Source  
&nbsp;&nbsp;micro SD card - see bill of materials for requirements

&nbsp;As well as the hardware, an SD card format software and terminal software will be required.  
&nbsp;This firmware installation video from Mellow 3D provides a useful overview of the process to get yourself oriented (or just follow along and ignore the blather below).

### Step 1
&nbsp;Navigate to [Team Gloomy GitHub Wiki](https://teamgloomy.github.io/fly_e3_pro_v3_connected_wifi.html)  
&nbsp;&nbsp;You should find yourself here:

![Connect Fly E3 Pro v3 via WiFi RRF 3 5 0 Annotated](https://github.com/user-attachments/assets/2fc37aba-29e4-4fb9-94b3-cfbb6e9adafe)
&nbsp;

Note the board specific firmware name and use the link for the **Most Recent Stable Release**

![Link to Stable Release](https://github.com/user-attachments/assets/11c197a0-0040-4f88-9bea-8f3ec0ec9097)

__Jumper Placement__  
We first need to understand how the axis Drive Numbers (an element of RRFfirmware) are related to the X, Y, Z, E0 and E1 ___drive connections and labelling___ on the Fly E3 v3 board (a design choice of Team Gloomy).  
&nbsp; Navigate to the [Team Gloomy Pin Names Wiki page](https://teamgloomy.github.io/fly_e3_pro_pins_3_5.html)

 
![Team Gloomy Pin Names](https://github.com/user-attachments/assets/5e0d8ffa-60df-4885-9661-d5457d2ecf7b)



Now we need to see how the ___RRFfirmware___ has been ___configured___ for the ___Core-R-$\Theta$ printer___ (a design choice of jyjblrd) in order to see how the Drive Numbers are related to the C, Z, X and B axes used by the Core-R-$\Theta$ and its extruder as well as how the endstops and fans are setup.  The configuration is defined by the .g text files in the sys folder in the SD Card directory we just made and can also be found in the reprap firmware config folder in the github repository.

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
 


