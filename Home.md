Welcome to the mbed-cloud-client-example_WizFi360 wiki!

# WizFi360 Arm® Pelion (mbed cloud) client example 

<p align="center">
  <img width="70%" src="K64F_WizFi360.jpg" />
</p>

## Module setting
- Connect WizFi360 module to K64F board.
- UART RX TX pin setting TX = D0, RX = D1

## Mbed Studio Project import

<p align="center">
  <img width="50%" src="M1.png" />
</p>

- Input URL : https://github.com/WIZnet-WizFi360/mbed-cloud-client-example_WizFi360.git
- Edit Program Name
- Add Program

<p align="center">
  <img width="50%" src="M2.png" />
</p>

 ## Add mbed-os Lib 
 - mouse pushes Right-click at Project name  into Open Terminal
<p align="center">
  <img width="50%" src="M4.png" />
</p>

 - Input "mbed deploy" in terminal

 <p align="center">
  <img width="100%" src="M5.png" />
</p>

 - Check mbed_app.json

<p align="center">
  <img width="100%" src="M3.png" />
</p>

## Arm Pelion Setting

 - Connect Arm Pelion Device Management and Login (https://portal.mbedcloud.com)
 - Create API Key 

 <p align="center">
  <img width="100%" src="P2.png" />
</p>

- Create Device Certificates

 <p align="center">
  <img width="100%" src="P3.png" />
</p>

- Save Certificate File

<p align="center">
  <img width="100%" src="P4.png" />
</p>

- Copy Certificate File in Project folder

<p align="center">
  <img width="100%" src="P5.png" />
</p>

## Build Program and Run Program

<p align="center">
  <img width="100%" src="M6.png" />
</p>

- Run Program log

<p align="center">
  <img width="100%" src="datalog.png" />
</p>

## Pelion result
- Device Registered
<p align="center">
  <img width="100%" src="P6.png" />
</p>

- If Pushes K64F button changed Pelion data.

<p align="center">
<img width="100%" src="P7.png" />
<img width="100%" src="P1.png" />
</p>
