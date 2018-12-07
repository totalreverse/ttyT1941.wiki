Table of Contents
=================

   * [Hardware Overview](#hardware-overview)
      * [Tacx products](#tacx-products)
   * [TACX Protocols](#tacx-protocols)
   * [Older Tacx trainers with wireless ANT ](#older-tacx-trainers-with-wireless-ant)
      * [Device parameters](#device-parameters)
      * [Commands and Answers](#commands-and-answers)
      * [Regualar Pages from the device](#regualar-pages-from-the-device)
         * [Cursor Control Page](#cursor-control-page)
   * [Modern Tacx trainers with wireless ANT FE-C](#modern-tacx-trainers-with-wireless-ant-fe-c)

# Hardware Overview

***This is a collection of information from the internet, together with own investigations. Not every information is confirmed***.

*** WORK IN PROGRESS ***

There are two major kind of brakes: magnetic (eddy current) brakes and motorbrakes. 

To control magnetic brakes, there are two ways: manually with a bowden control cable or electrically. The motorbrakes are always controlled electrically.

A (manual) magnetic brake is controlled by a bowden cable, which changes the distance of magnets to a rotating plate. 

For electrical brakes, some kind of device controls the motor force or an (electrical) magnetic field. 

The unit can be a stand-alone unit or a computer controlled unit. Sometimes the controller is inside the brake and sometimes the controller is an external head unit connected to the brake by wire or wireless. The cable is always a full connected 6P6C RJ12 (RJ-25) cable. The wireless technology of the TACX brakes are always ANT+. But there are two different ANT+ protocols. Older brakes talk a proprietary protocol. The newer brakes talk a portable ANT FE-C protocol (fitness equipment control). 

"Wheel On" magnetic brakes are

* Basic, Excel and Grand Excel (sometimes called Cycleforce ...) 
* i-Magic 
* Flow
* Vortex 
* Satori (non electrical, but with wireless feedback)

"Wheel On" Motorbrakes are

* Fortius 
* Cosmos 
* Bushido 
* Genius

"Direct Drive" magnetic (electrical) brakes are

* Flux (S), Flux 2

"Direct Drive" motorbrakes are

* Neo, Neo 2


Tacx calls some of their trainers "*smart*". *Smart* means, that these trainers support the standard ANT FE-C protocol together with Bluetooth. 

Other name additions are *VR*, *Multiplayer* (typically bundled with software and a steering device). 

Note: There is a so called "PC Smart Upgrade (T2990)". This is a bundle with TTS4 (advanced), a wireless "control device" (including a receiver for legacy heart belts) and an USB ANT+ antenna. The "control device" talks the proprietary ANT+ protocol. 

## Tacx products 


Abbreviation | Description             
----------|-------------------------
MB        | motor brake              
EC        | eddy current (magnetic) 
50        | 50 Hz / 230 V (Europe)   
60        | 60 Hz / 110 V (US)       
HU        | head unit 
RJ12      | RJ12 cable 
ANT       | legacy ANT+
ANTFEC    | ANT FE-C controlled
Acc       | Accessory

First some notes about 32 and 64 bit compatibility of some of the PC products: The (non wireless) PC head units are plain vanilla USB (1.1) and they work with 32 bit and 64 bit. The problem with the older head units is, that TACX do not support a firmware loader for the older firmware and the newer TTS software does not support the older communication protocol of the T1902 firmware. 

Tacx Part No. | Cat | Type | Year | Description | Additional Information
--------------|-----|------|------|-------------|-----------
T1601  | Brake  | EC, 50    | 199x | Cycleforce ***Excel***/***Basic*** brake | similar, but not identical to Flow brake i.e. New T1904 and T1932 can not drive the old T1601
T1620  | Bundle | EC, 50 | 1995 ? | Cycleforce ***Excel*** : Bundle with T1601 brake and T1642 head unit 
T1640  | Bundle | EC, 50 | 1995 ? | Cycleforce ***Grand Excel***: Bundle with T1601 brake and T1642 head unit | also contains a so called 'grand excel USB interface' ?
T1642  | Unit   | HU, EC, 50 | 1995 ? | Cycleforce ***Excel*** stand-alone head unit (has parallel port to connect PC or Printer)
T1652  | Unit   | HU, EC, 50  | 1995 ? | Cycleforce ***Basic*** stand-alone head unit 
T1670  | Bundle | EC, 50 | 1995 ? | Cycleforce ***Basic*** with T1601 brake and T1652 stand-alone head unit
T1680  | Bundle | EC, 50 |    |   ***Flow*** with magnetic T1901 brake, T1682 head unit and T1690 skyliner
T1682  | Unit   | HU, EC, 50/60 |    | orange ***Flow*** stand-alone head unit
T1684  | Bundle | EC, 60 |    | ***Flow*** T1911 brake (US) with T1682 head unit and T1690 skyliner
T1690  | Acc    |        |    | front wheel skyliner

<br/>

Tacx Part No. | Cat | Type | Year | Description | Additional Information
--------------|-----|------|------|-------------|-----------
T1900  | Bundle | EC, 50 |    |  ***i-Magic*** with T1901, solid green head unit and TTS3 software
T1901  | Brake  | EC, 50 |    | ***Flow***, ***i-Magic*** brake 
T1902  | Unit   | EC/(MB), 50/60 | ?  | *solid green* head unit | Needs firmware after every power up. Compatible to brakes T1601, T1901, T1911 (and even to T1941, T1946 motor brake with special firmware)
T1904  | Unit   | EC/MB, 50/60 | ?  | *green ring* head unit. | built-in firmware. Can drive brakes T1901, T1911, T1941, T1946. ***NOT*** compatible with T1601
T1905  | Acc    |  |  | steering frame for T1901, T1904, T1935, T1942
T1911  | Brake  | EC, 60 |  | ***Flow***, ***i-Magic*** brake  (US version)
T1912  | Brake  | EC, 60 |  | ***i-Magic*** with T1911, solid green head unit and TTS3 software (US)
T1915  | Upgrade Kit | EC/(MB), 50/60 | | ***i-Magic*** upgrade Kit: T1902 head unit and software
T1925  | Upgrade Kit | EC/(MB), 50/60 | | ***Fortius*** upgrade kit: T1932 *Blue Ring* head unit with software (TTS4 Basic?)
T1930  | Bundle |  | | ***Fortius*** Multiplayer  T1941 (220V/50Hz), T1905 Steering Frame, Software, T1932
T1932  | Unit | EC/(MB), 50/60 | | *blue ring* head unit
T1935  | Bundle |  | | ***Fortius*** Multiplayer, T1946 (110V/60Hz) T1905 Steering Frame, Software, T1932
T1940 | Bundle |  | | ***Fortius*** Bundle 220V/50Hz T1941, T1932 (WITHOUT steering frame, and without 1 year multiplayer license)
T1941 | Brake |  | | ***Fortius*** Motorbrake   220V/50Hz
T1941.50 | Acc |  | | ***Fortius*** power unit   220V/60Hz 
T1942 | Unit |  | | ***Fortius*** *solid blue* head unit
T1945 | Bundle |  | | ***Fortius*** Bundle 110V/60Hz T1946, T1932 (WITHOUT steering frame, and without 1 year multiplayer license)
T1946 | Brake |  | | ***Fortius*** Motorbrake   110V/60Hz
T1949.50  | Acc |  | | ***Fortius*** power unit   110V/60Hz 

<br/>

Tacx Part No. | Cat | Type | Year | Description | Additional Information
--------------|-----|------|------|-------------|-----------
T1960 | Bundle | EC | 2008 | ***Vortex***, 50 Hz Magnetic Brake with 8 neodyn and (legacy) Antplus Head Unit | [Tacx PDF](http://tacx.com/support/manuals/trainers/TacxVortexT1960_B.pdf])
T1970 | Bundle | MB |  ? | ***Cosmos*** T1941 Motorbrake with Standalone head unit
T1980 | Bundle | MB | 2008 | ***Bushido*** Brake with stand alone head unit| No power required, ANT+ [TACX PDF 1](https://tacx.com/wp-content/themes/tacx/spareparts/T1980_Bushido_Tech_Info_1207.pdf) [TACX PDF 2](http://tacx.com/support/manuals/oldtrainers/T1980.25_Tacx%20Bushido_Assembly.pdf)

<br/>

Tacx Part No. | Cat | Type | Year | Description | Additional Information
--------------|-----|------|------|-------------|-----------
T2000 | Bundle | MB | 2012 | ***i-Genius*** Multiplayer | brake with T2022, T2028, TTS4 software, T2420 steering (blacktrack) and multiplayer license 
T2010 | Bundle | MB| | ***i-Genius*** Multiplayer smart | probably later rebranded to Genius Smart (T2080), 
T2020 | Bundle | MB| | ***i-Genius***  |  brake with T2022, T2028, TTS4 software
T2022	| Acc | MB| | ANT+ Controller | Bushido, Genius/Ironman interface 'blue ufo' handle bar controller talking legacy ANT+ protocol
T2028	| Acc | MB| | ANT+ Antenna | USB ANT+ receiver with antenna and a long USB cable 
T2050 | Bundle | MB| | ***Ironman*** | Rebranded T2020 i-Genius ?
T2060 | Bundle | MB| | ***Ironman*** smart | Rebranded T2080FC plus World Championship Kona DVD
T2080 | Bundle | MB| 2015 | ***Genius*** Smart | ANT+ FE-C and Bluetooth, controlled via App
T2080FC | Bundle | MB | | ***Genius*** Smart Full Connect | ANT+ FE-C and Bluetooth plus T2022, T2028, TTS4 software

Power and slope Limits for Genius trainers are 2000W and 20% 

<br/>

Tacx Part No. | Cat | Type | Year | Description | Additional Information
--------------|-----|------|------|-------------|-----------
T2162 | | | | (green) i-vortex head unti?	 | green sides, ANT+ wireless
T2170 | | | | ***i-Vortex*** | 
T2171	| | | | | i-Vortex resitance unit 110/230 Volt
T2172	| | | | ***i-Vortex*** head unit | gray with blue sides, ANT+ wireless
T2179	| | | | | Skyliner, vortex, i-vortex, Flow ...
T2180 | | | | ***Vortex*** Smart | 
T2181	| | | | | Vortex Smart resistance unit
T2180FC | | | | ***Vortex*** Smart Full connect |

<br/>

Tacx Part No. | Cat | Type | Year | Description | Additional Information
--------------|-----|------|------|-------------|-----------
T2200  | EC, 50Hz | | 2011  | ***Flow***  | 
T2210  | EC, 60Hz | | | ***Flow*** (60 Hz US) | 
T2220  | EC, 50Hz| | 2011  | ***Flow*** Multiplayer | 
T2230  | EC, 60Hz  | | 2011  | ***Flow*** Multiplayer (60 Hz US)  | 
T2240  | EC | | 2017? | ***Flow*** Smart |  ANT+ FE-C and Bluetooth, controlled via App
T2240FC| EC | | 2017? | ***Flow*** Smart Full connect | ANT+ FE-C and Bluetooth plus T2022, T2028, TTS4 software
T2250  | EC, 50Hz | | 2012  | ***i-Flow*** | 
T2250  | EC, 60Hz  | | 2012  | ***i-Flow*** (60 Hz US)  | 


# TACX Protocols

## The T1902 'legacy' protocol: 6 Bytes OUT, 21 Bytes IN

### Outbound: 

The device can send up to 6 bytes. Less bytes are allowed. 

Bytes No. | Description  | Notes
----------|--------------|----------
0 | desired 'force' value. | Range is 0x00...0xFF<br/>0x80 is 'neutral' (electrical magnetic field switched off).<br/>Values less than 0x80 reduce brake force (electrical magnetic field reduces the static magnetic fields) and values greater than 0x80 increase the brake force (electrical magnetic field increase the static magnetic fields).
1 | start/stop control | Only Bits 0-2 are used: <br/><br/>* 0x01 PAUSE/START manual control of stop watch<br/>* 0x02 AUTOPAUSE - if wheel is less than '20' <br/>* 0x04 AUTOSTART if wheel is greater or equal 20<br/><br/>To force a start without wheeling you need to start the stopwatch (Bit0=1) and disable auto-stopping (Bit1=0). Bit2 does not matter.<br/><br/>Auto-Start/Stop is achieved with 0x06
2 | Set stop watch high byte | optional
3 | Set stop watch mid byte  | optional
4 | Set stop watch low byte  | optional
5 | Set stop watch hundreds  | optional, different for older firmwares

### Inbound

Bytes No. | Description  | Notes
----------|--------------|----------
0 | Status and Cursors | Bit0: 0x01=HeartBeat<br/>Bit1: 0x02=Power-Detect<br/>Bit2+3: Powerline frequency<br/>* 0x0C: 50Hz<br/>* 0x08: 60Hz<br/>* 0x04: unused<br/>* 0x00: <50Hz<br/>Bit4: 0x10=Enter  Button<br/>Bit5: 0x20=Down Button<br/>Bit6: 0x40=Cancel Button<br/>Bit7: 0x80=Up Button<br/>  
1 | WheelSpeed High| turns of the wheel in the last second?
2 | WheelSpeed Low |
3 | Cadence | RPM (revelation per minute)
4 | Heartrate | BPM (beats per minute)
5 | Stopwatch Seconds High |
6 | Stopwatch Seconds Mid |
7 | Stopwatch Seconds Low |
8 | Stopwatch Hundreds |
9 | Resistence value of brake |
10 | PedalSensor | Bit 5: 0x00 or 0x10
11 | Axis 1 | floating between 0xBf-0xC3
12 | Axis 2 | 0x00-0xff Steering if plugged<br/>https://en.wikipedia.org/wiki/Game_port
13 | Axis 3 | Unused? always 0x00 
14 | Axis 4 | Unused? always 0x00 
15 | Counter | running 0-255 every 70-80 ms, (old firmware fa, 1a)
16 | Wheel Count | Number of Counts of (metal) wheel since last call (~70-80ms)?
17 | Year | YY: individual Year of production of YOUR unit (20YY)
18 | Serial High| YOUR individual Device-ID (high) 
19 | Serial Low | YOUR individual Device-ID (low)
20 | Firmware-Version |  0x1c new, 0x1a old

Bytes 17-19: matchs YOUR sticker on head unit backside

## Newer USB 12/48 Bytes protocol

Protocol with Firmware Renum.... for T1942

Outbound Version Message 

Bytes No. | Description  | Notes
----------|--------------|----------

Inbound Version Message  

Bytes No. | Description  | Notes
----------|--------------|----------


Outbound Control Message 

Bytes No. | Description  | Notes
----------|--------------|----------

Inbound Control Message  

Bytes No. | Description  | Notes
----------|--------------|----------

## Newer USB 12/64 Bytes protocol

The T1904 and T1935

<br/><br/>

# Older Tacx trainers with wireless ANT+ 

All devices are using the default network key. The default key is set after reset of the ANT dongle. So, reset the usb dongle to (re)set all you networks to default network key.

## Device parameters

Brakes and other devices are using several different channels, periods and device types. 

Tacx Device Name    | ANT Device-Type (*1)| Channel frequency | Channel period| =Hz  | Notes
--------------------|-----------------|-------------------|---------------|----|--
(i)Vortex Brake     | 0x3d  | 66 = 0x42 | 0x2000 = 8192 | 4 Hz | GoldenCheetah has demystified the protocol. Check i.e. [ANT.h](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/src/ANT/ANT.h) and [ANTMessage.cpp](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/src/ANT/ANTMessage.cpp)
Vortex Display      | 0x3e  | 78 = 0x4e | 0x0f00 = 3840 | ~8.53 Hz | T2172 light-blue, T2162 yellow-green
Bushido Brake       | 0x51  | 60 = 0x3c | 0x1000 = 4096 | 8 Hz | [pyBushido](https://github.com/jovial/PyBushido) and [Cyclismo](https://github.com/fluxoid-org/CyclismoProject/wiki/Tacx-Bushido-Brake-protocol) both have demystified the protocol
Bushido Display     | 0x52  | 60 = 0x3c | 0x1000 = 4096 | 8 Hz | hosts sends 4E #ch# AC commands
Genius Brake        | 0x53  | 60 = 0x3c | 0x1000 = 4096 | 8 Hz | 
Blacktrack Steering | 0x54  | 60 = 0x3c | 0x0800 = 2048 | 16 Hz | Steering T2420. Probably also NEO track T2430. Slave => Master: Keep alive ?  [01 00 00 00 00 00 00 00] ? steering 
Cursor Control      | 0x55  | 60 = 0x3c | 0x1000 = 4096 | 8 Hz| The small blue round (Bushido head unit) controller  
Flux Brake          | 0x56  | 66 = 0x42 | 0x2000 = 8291 | 4 Hz | TTS4 knows this device, but maybe it was never released (with legacy ANT protocol) Keepalive / Control messages from host to brake: host sends: 4E #ch# 10 00 00 aa 7e 00 00 00
Flow Brake          | 0x5f  | 66 = 0x42 | 0x2000 = 8291 | 4 Hz | Same as Flux Brake: see above 

Note *1: With ANT+ *Pairing Bit* add 0x80 to the ANT Device-Type

## Commands and Answers

All older Tacx ANT+ devices handle at least the 3 commands. A command always starts with "AC" followed by the command number.
All answers start with "AD" followed by the command number followed by the payload.

Host Cmd Nr | type | Data from Host | Answer (example)| note
----------|---|------------|--------------|---
01 | Get Device Serial | ac 01 00 00 00 00 00 00 | ad 01 01 0c 00 00 25 78  | Big endian: "01"=20 ("00"=19??), "0c"=12 year of production, "00 00 25 78" is MY serial => 20-12-09592
02 | Get SW Version | ac 02 00 00 00 00 00 00 | ad 02 01 01 01 e9 00 00 | Big endian: here 01.01.01e9 = 1.1.489
04 | Battery Status | ac 04 00 00 00 00 00 00 | ad 04 03 xx xx xx xx xx | Here 03 = OK, xx xx xx xx xx contains data from the last command


ANT+ Battery Status Values

Status    | Value | Notes
----------|-------|-----
 New      |   1   |
 Good     |   2   |
 OK       |   3   |
 Low      |   4   |
 Critical |   5   |
 Charging |   6   | Not used?
 unknown  |   7   |

<br/><br/>

## Regualar Pages from the device

Every devices send regualar data pages.

### Cursor Control Page 

Byte | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 
-----|---|---|---|---|---|---|---|--
Value| 00| 00| 0x| FF| 00| 00| 00| 00  

Byte 2 contains a 4 bit (OR-ed) value with

 Bit Nr. | value | meainng
 --------|-------|----
 0       | x = 1 | Up
 1       | x = 2 | Right
 2       | x = 4 | Down 
 3       | x = 8 | Left

<br/><br/>


# Modern Tacx trainers with wireless ANT FE-C

Not much to describe here. The brake talks standard ANT FE-C 


