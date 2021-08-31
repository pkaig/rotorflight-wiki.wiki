### Install Rotorflight-Configuration
Start by downloading and installing the latest Rotorflight-configurator [[snapshot|https://github.com/rotorflight/rotorflight/wiki/Snapshots]] 

### Install Drivers
Install the STM USB Drivers from the links (actually not sure if they all need to be loaded.....) 

### Flash Firmware to FC

![Step 1](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic1.png)

Connect the flight controller to USB and click on **[Update Firmware]** then **[Load Firmware Local]**. Choose a firmware HEX file either downloaded from a [[snapshot|https://github.com/rotorflight/rotorflight/wiki/snapshot]] or compiled from the source code (## Link needed. As per heliflight3D). Make sure the target HEX is built for your flight controllers processor (e.g. STM32F411, STM32F405, STM32F722 etc)  

![Step 2](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic2.png)

Click on **[Flash Firmware]** to load firmware to the flight controller. Once complete it should show **[Programming Successful]**

![Step 3](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic3.png)

### Configure using dump file 
The flight controller now has Rotorflight firmware; however, in this state there are no pins configured. The FC does not know how to talk to the ESC's, servos, receiver etc. We need to load a configuration dump file to assign these inputs and outputs.  

Click on the **[Connect]** icon in the top right hand of the screen. 

![Step 4](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic4.png)

A warning message will be displayed letting you know that nothing is configured yet.. Just click **[Close]**..

![Step 5](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic5.png)

Click on **[Enable Expert Mode]** to expand the list of Tabs available. Click on **[CLI]**

![Step 6](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic6.png)

Open the dump file in a text editor (e.g. notepad++). **Select all** the text and **copy**

![Step 7](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic7.png)

Click in the Rotorflight-configurator command line and **paste** and then **Enter**.   

![Step 8](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic8.png)

When the file is loaded completely type **SAVE** and **ENTER**. The FC will now reboot.

![Step 9](https://github.com/pkaig/rotorflight-wiki/blob/main/Firmware%20flashing%20and%20configuring/pic9.png)


