# Introduction

Welcome to the Reverse Engineering Tado wiki!

I was fed up with there being no solution to the poor coverage of the Tado Internet Bridge device.  I tried placing it in many different locations within my home but it would never connect to all devices at once.  There are two solutions I came up with:
1. Improve the RF range by redeveloping the hardware, or
2. Develop a repeater device

Option 1 would likely be too costly to develop in terms of time and money, and option 2 would be too time consuming, so I opted to look into both a little deeper before making a decision.
To begin with, the Tado Internet Bridge would need to be reverse engineered to understand the hardware design and communication protocols used within the device.

Breaking the design into several sections

* [Inside the Internet Bridge](Inside-the-Internet-Bridge) - General teardown and analysis of the PCB.
* [RF Hardware](RF-Hardware) - Description of the 868MHz hardware and how to improve range by modifying the hardware.
* [CC110 Register Configuration](CC110-Register-Configuration) - Breakdown the configuration of the RF transceiver.
* [RF PHY Parameters](RF-PHY-Parameters) - The RF parameters used to communicate between devices.
* [Over-The-Air Packet Sniffing](Over-The-Air-Packet-Sniffing) - Introduction to sniffing Tado packets over the air.
  * [TI Packet Sniffer 2](TI-Packet-Sniffer-2) - A guide to installing and configuring TI's Packet Sniffer 2 (THE BEST OPTION)
  * 

## Working solution #1 TI PACKET SNIFFER 2.18.1
For this option the cheapest known working sniffer hardware appeared to be the [CC1111EMK868-915](https://www.ti.com/tool/CC1111EMK868-915), priced at £70.

Go to the [TI PACKET SNIFFER](https://www.ti.com/tool/PACKET-SNIFFER) page and scroll down to the downloads section.
* PACKET-SNIFFER-2 — SmartRF Packet Sniffer 2 
* **PACKET-SNIFFER — SmartRF™ Packet Sniffer 2.18.1 <--- This one**

Download and install the PACKET-SNIFFER software.

Connect the sniffer dongle and load the following configuration file [Tado config CC1111 SmartRF.prs](https://github.com/sdegeorgio/Tado_Playground/blob/main/OTA%20Sniffer/TI%20PACKET-SNIFFER/Tado%20config%20CC1111%20SmartRF.prs). This file was created using [Smart RF Studio 7](https://www.ti.com/tool/SMARTRFTM-STUDIO) by entering the RF parameters found in the previous section.

Start the packet sniffer software using the "Generic" option.

<img width= 500 src='https://github.com/user-attachments/assets/88d2ed5c-a9ec-4e04-ad53-7c465c18eac4'>

In the Radio Configuration tab, load the [Tado config CC1111 SmartRF.prs](https://github.com/sdegeorgio/Tado_Playground/blob/main/OTA%20Sniffer/TI%20PACKET-SNIFFER/Tado%20config%20CC1111%20SmartRF.prs) file and click the play button in the toolbar.  Within a few seconds you will see packets captured as shown here.  If not, its likely the channel frequency used is different to the one found above and should be adjusted.

<img width=500 src='https://github.com/user-attachments/assets/f15c11d8-5533-4119-a297-b4a69d4137a1'>

An example packet capture from the TI packet capture app can be found here: [Tado OTA packet capture.psd](https://github.com/sdegeorgio/Tado_Playground/blob/main/OTA%20Sniffer/TI%20PACKET-SNIFFER/Tado%20OTA%20packet%20capture.psd)


***
Teardown and analysis by Stephan de Georgio 2025.