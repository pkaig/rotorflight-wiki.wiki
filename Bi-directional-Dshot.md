### Several
Several features of Rotorflight require telemetry data for the motor speed such as the Govenor and RPM Filtering.  [[More details on Bi-directional Dshot and RPM filtering |https://github.com/betaflight/betaflight/wiki/Bidirectional-DSHOT-and-RPM-Filter]]  

### 'Bi-directional Dshot'

Bi-directional dshot is an ESC protocol which enables communications in both directions between the FC and the ESC. The speed command can be sent by the FC to the ESC and the ESC responds by sending the current motor eRPM (electrical RPM).

   
#### 'BLHeli_32'
Bi-directional dshot is fully supported from firmware version 32.7.0 onward  

#### 'BLHeli_s'
BLHeli_s ESC's do not support bi-directional Dshot. In order to access this functionality with a BLheli_s ESC, aftermarket firmware must be flashed. There are currently 3 options for this: 

##### 'BLheli_M'
Can be used but has issues after firmware version 16.73. 

##### 'JESC'
Jesc is a paid firmware version for BLheli_s ESC's which supports Bi-directional Dshot [[https://jflight.net/index.php]]. 

##### 'Bluejay'
Bluejay is an open source firmware for BLheli_s ESC's which supports Bi-directional Dshot [[https://github.com/mathiasvr/bluejay]]. Bluejay firmware has been used successfully for several Heliflight & Rotorflight builds. Bluejay is capable of flashing individual settings to each ESC (tail and main) which is important when using an all in one (AIO) board. Bluejay also has firmware that disables damped_light (regenerative breaking) which if left on the main motor can result in rapid yawing on throttle hold.    

Bluejay can be flashed to the ESC via betaflight passthrough. After connecting the ESC to the FC and assigning the correct resource pins open the [[online configurator|https://esc-configurator.com/]].     



