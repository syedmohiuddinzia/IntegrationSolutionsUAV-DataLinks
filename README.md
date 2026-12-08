# DataLink Communication Report

![img1](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/1.png)

## What is datalink
![img2](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/2.png)
<br>
A data link is a communication system that enables two or more devices to exchange data wirelessly or through a wired connection. In this application, the T900 telemetry system establishes a wireless communication link between the ground control station and the drone using the 900 MHz frequency band. It employs frequency-hopping technology to improve communication reliability, mitigate interference, and maintain a stable data connection between the airborne and ground systems.

## T900 Telemetry
<p align="left"><img src="img/3.png" alt="First image" height="180"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="img/4.png" alt="Second image" height="180"/></p>
The T900 telemetry system is manufactured by Tianzen and operates in the 900 MHz frequency band. Although it serves a similar purpose to the Microhard P900, the two systems have different internal architectures, firmware, and configuration parameters.
Therefore, they are not directly compatible and cannot be paired to establish a communication link with each other. Matching T900 units must be used together to ensure compatibility and reliable communication.

## Availability of datalink in Market
![img5](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/5.png)
<br>
The T900 telemetry system, manufactured by Tianzen, operates in the 900 MHz frequency band and serves a similar purpose to the Microhard P900. However, the two systems differ in their internal architecture, firmware, and configuration parameters. Consequently, they are not directly compatible and cannot establish a communication link when paired together. To ensure reliable communication, compatible radio units from the same system should be used.

## Problem Statement
![img6](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/6.png)
<br>
Approximately 40 T900 telemetry units were supplied by the previous Chinese company. Of these, 10 units became non-operational due to malfunctions encountered during use and a lack of specialized troubleshooting expertise. The remaining 30 units are still available in H3's inventory. However, the units had not been configured and paired to establish communication. Specialized technical knowledge was therefore required to troubleshoot the equipment, configure the Master and Slave units, and establish a reliable communication link between them.

## Solution Statement
<img align="right" width="220" src="img/7.jpeg" alt="img7">
Initially, identifying the exact telemetry product was challenging because the external casing did not provide
sufficient information about the manufacturer, model, or configuration. To identify the device, the casing was carefully
removed, and the internal OEM board was inspected while following appropriate electrical and electrostatic discharge
(ESD) safety precautions. The inspection revealed that the module's physical appearance and general functionality
resembled those of the Microhard P900 900 MHz radio modem. Based on this initial observation, the Microhard P900
user manual was consulted as a reference for understanding the configuration interface and developing an initial troubleshooting procedure. However, the Microhard documentation was treated as a reference only, since the internal
architecture and configuration commands of the T900 could differ from those of the original Microhard product.
<br clear="right"/>
During the inspection, a small push button was identified on the OEM board. This button was used to initiate the module's default configuration or startup procedure. The button was held in the required position while the board was powered on, following the procedure identified during the initial investigation. Once the module powered up, a serial communication connection was established with a computer using SSCOM serial terminal software. The serial interface was initially configured with the default communication parameters of 9600 baud, 8 data bits, no parity, and 1 stop bit (8N1).

![img8](img/8.png)

After successful initialization, the module displayed a welcome message in SSCOM, confirming that the board was powered and that serial communication with the computer had been established. This initial response provided a useful starting point for identifying the device, inspecting its firmware information, retrieving its configuration parameters, and proceeding with further troubleshooting and radio-link configuration. The welcome message and subsequent configuration output were recorded for documentation and analysis, as shown in the diagram below.
```
Welcome To Use T900
OK
```
After confirming that the data link modules were accessible through the AT command interface, the configuration parameters could be inspected and modified using the supported AT commands. The command AT&V was initially executed to retrieve the module's current configuration and firmware information. This command displayed the operating mode, network type, wireless transmission rate, network ID, unit and destination addresses, serial baud rate, data format, transmission power, packet retransmission settings, repeater configuration, encryption status, and available RSSI readings. Reviewing these parameters helped determine the current operating status of each module, identify configuration mismatches, and establish the
necessary settings for pairing the ground and airborne telemetry units.
```
AT&V
```
The AT&V command returned the complete configuration and identification information available for the data link module. The output included the hardware, firmware, and software versions, serial number, network type, operating mode, wireless transmission rate, RF output power, network ID, unit and destination addresses, serial baud rate, data format, packet retransmission settings, repeater configuration, encryption status, and RSSI readings. This information was used to assess the module's current configuration and identify the parameters required for establishing communication between the ground and
airborne units.
```
[01:24:19.198]IN¡û¡ôat&v
T900
900MHz Hopping Radio System
Fver 91330108321904465R
Hardware Version 60168A-30-IPEX
Firmware Version 3002-20230505-0A
Software Version 0130-20230504-0A
Serial Number 01-20230506-1829
Network Type S133=1 Operating Mode S101=0
Wireless Link Rate S103=0 Output Power(dBm) S108=30
NetWork Address(ID) S104=202407030 Unit Address S105=0
Synchronous Address S118=0
[01:24:19.710]IN¡û¡ôDestination Address S140=0
Serial Baud Rate S102=1 Packet Retransmissions S113=0
Data Format S110=1 Serial Channel Mode S142=0
Repeater Y/N S141=0 Repeater Index Use Gpio S143=0
Encryption Enable S159=0 Repeaters Index S114=1
RSSI Form Master(dBm) S123=-255 RSSI Form Slave(dBm)
S124=-255
OK
```
After reviewing the T900 radio configuration, the unit was identified as operating in Master Mode (S101=0), with point-to-point communication enabled (S133=1). The wireless transmission rate was configured to 172800 (S103=0), and the RF output power was set to 30 dBm (1000 mW). The network ID was 202407030 (S104), while both the unit address (S105) and destination address (S140) were set to 0. The synchronous address was also set to 0 (S118). The serial interface was configured for 115200 baud (S102=1), with data format 1 (S110) and serial channel mode 0 (S142). Packet retransmissions were disabled
(S113=0), repeaters were disabled (S141=0), GPIO-based repeater index selection was disabled (S143=0), and the repeater index was set to 1 (S114=1). Encryption was disabled (S159=0). Both master and slave RSSI readings were reported as -255 dBm (S123 and S124), indicating that valid signal-strength measurements were not available in the displayed output. The hardware version was 60168A-30-IPEX, the firmware version was 3002-20230505-0A, and the software version was 0130-20230504-0A. The unit's serial number was 01-20230506-1829. These parameters provided an overview of the radio's existing configuration and served as a baseline for further troubleshooting and establishing the intended air-to-ground communication link.

Another T900 telemetry unit of the same model was connected to the computer, and its configuration parameters were retrieved using the AT&V command. Upon comparison, it was found that the telemetry units shared the same factory configuration settings. Since the units were not individually configured for communication, it was decided to assign appropriate Master and Slave operating modes and configure the necessary network parameters to establish communication between each pair. This process aimed to make the available telemetry units operational and suitable for use in the ground-to-air communication
system.

## For Master Configuration (Ground Station)
The following AT commands were executed to configure the T900 data link module as the Master unit for the ground station. The AT&F10 command loaded the factory-default parameters for point-to-point Master Mode. The ATS102=2 command set the serial baud rate to 57600 bps, while ATS104=725527 assigned the network ID required for communication with the corresponding Slave unit. The AT&W command saved the configuration parameters to the module's memory. Finally, the AT&V command was executed
to display the current configuration and verify that the settings had been applied successfully.
<br>
![img9](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/9.png)

For Slave Configuration (Airborne)
The following AT commands were executed to configure the T900 data link module as the Slave unit for the airborne system. The AT&F11 command loaded the factory-default parameters for point-to-point Slave Mode. The ATS102=2 command configured the serial baud rate to 57600 bps, while ATS104=725527 assigned the same network ID as the Master unit to enable communication within the same network. The AT&W command saved the configuration parameters to the module's memory. Finally, the AT&V command was executed to display the current configuration and verify that the settings had been applied. This configuration established the intended Master/Slave arrangement, subject to confirming the local and destination addressing requirements for the specific T900 firmware.
<br>
![img10](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/10.png)

Now another same equipment was connected and its settings were checked and it was found that all the telemetries had the same configuration from the factory. Therefore it was decided to configure them for master and slave configurations so it pairs. 

Post Configuration Connections
<br>
![img11](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/11.png)
After configuring both telemetry units, they were powered off and left disconnected for a few seconds before being powered on again to apply the saved settings. Both units were then connected to the laptop through USB-to-RS232 cables to verify serial communication. Following the restart, successful communication between the Master and Slave units was observed, confirming that the configuration procedure had established a working data link between the two T900 telemetry modules.

After successfully establishing communication between the Master and Slave telemetry units, the Slave data link was disconnected from the USB-to-RS232 cable and connected to the flight controller's extension board. The flight controller was then powered on, and the ground control software was launched to verify the telemetry connection between the airborne system and the ground station.
<br>
![img12](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/12.png)

The ground control software was configured to use the Master data link with the appropriate serial communication settings. After applying the configuration, a connection was successfully established between the ground station and the flight controller through the T900 telemetry pair. The successful connection was observed and documented in a video recorded using a mobile phone, providing visual evidence that the configured data link was operational.

## Conclusion
The troubleshooting process confirmed that the T900 telemetry units were fully functional and that the issue was primarily related to their configuration rather than hardware failure. Previously, the lack of personnel with the necessary data link configuration and troubleshooting skills had prevented the units from being used effectively. By identifying the correct configuration parameters, configuring the Master and Slave units, and successfully establishing communication with the flight controller and ground control software, the issue was resolved without replacing the equipment or purchasing new telemetry systems.
This achievement is estimated to have saved the company approximately USD 5,000 10,000 in potential replacement and procurement costs. In addition to the direct cost savings, the solution restored the usability of the existing inventory and demonstrated the value of in-house technical expertise and systematic troubleshooting. Considering the technical effort, successful resolution, and financial benefit to the company, a special performance bonus is requested in recognition of this contribution.

## Future Work
In the future, these T900 telemetry units could also be used to extend the communication range between the airborne system and the ground station by introducing repeater units at suitable intermediate locations. The repeater configuration could help overcome range limitations and improve communication coverage where direct communication between the air and ground units is insufficient. This approach would allow the existing telemetry inventory to support more flexible communication network configurations, subject to the radio system's repeater capabilities, appropriate placement, and successful testing of link reliability and latency.
![img13](https://github.com/syedmohiuddinzia/IntegrationSolutionsUAV-DataLinks/blob/main/img/13.png)
