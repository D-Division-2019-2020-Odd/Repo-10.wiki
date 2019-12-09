# SPRINT 1 BUILDING PHASE

### a. Sub system name

Addition of cups

### b. Fabrication plan

Acrylic sheet bent and structured in the required manner for adding cups with foam sheet rectangular strip which is to be attached to "servo sg-90" to act as a barrier for the cups entering into the next subsystem.

### c.Interaction aspect details

 Energy Interaction : power is being supplied Bluetooth module and servo sg-90.
 
Data Interaction : data is sent by user and is recieved by bluetooth module with the help of microcontroller.

Special Interaction : The addition portion is being connected to the crushing portion using l clamps, nuts, bolts. 

### d.Built subsytem image
![add cups](https://github.com/D-Division-2019-2020-Odd/Repo-10/blob/master/IMG_20191209_220806.jpg)
# Sprint1 TESTING PHASE.

## FUNCTIONALITY TEST REPORT

|Functions|Planned inputs| Test procedure|Expected output|Pass/Fail|
|------|------|------|-------|-----|
|Bluetooth|Scan device and make servo rotate|Using simuling stateflow|If data==1,servo rotates from 0 to 180| Pass |
|servo| make servo rotate 0 to 180 |Using simuling stateflow|Expected servo to rotate 180| Pass |