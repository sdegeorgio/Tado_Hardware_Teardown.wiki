# Introduction

Welcome to the Reverse Engineering Tado wiki!

I was fed up with there being no solution to the poor coverage of the Tado Internet Bridge device.  I tried placing it in many different locations within my home but it would never connect to all devices at once.  There are two solutions I came up with:
1. Improve the RF range by redeveloping the hardware, or
2. Develop a repeater device

Option 1 would likely be too costly to develop in terms of time and money, and option 2 would be too time consuming, so I opted to look into both a little deeper before making a decision.
To begin with, the Tado Internet Bridge would need to be reverse engineered to understand the hardware design and communication protocols used within the device.  Pulling it apart you can see the following:


| Top side             |  Bottom side |
|---|---|
| <a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20-%20PCB%20top%201.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20-%20PCB%20top%201.png" alt="PCB top side" width="300"></a> | <a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20bottom%201.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20bottom%201.png" alt="PCB top side" width="300"></a> |

The hardware consists of:

* [STM32F411CEU6 ](https://www.st.com/resource/en/datasheet/stm32f411ce.pdf)microcontroller
* [TI CC110L ](https://www.ti.com/lit/ds/symlink/cc110l.pdf)RF interface tuned to 868MHz
* [ENC28J60-I/ML](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39662e.pdf) 10BASE-T Ethernet controller / MAC / PHY

# Hardware block diagram
<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20Block%20Diagram.png">
<img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20Block%20Diagram.png" alt_text="Internet bridge block diagram" width=600></a>

# RF Hardware
## Antenna
The 868MHz antenna is a compact [helical antenna developed by TI](https://www.ti.com/lit/an/swra416/swra416.pdf). By the datasheet's own admission, the efficiency is poor which ensures the range of the Internet Bridge device is less than it could be had a less space constrained design been used.

## RF Path
The differential RF output of the CC1101L, pins 12 and 13 feed a balun to provide a single ended feed to the antenna.  The RF signal passes through an insert-to-break connector which is likely to be:

* [Murata MM8130-2600 SWF connector](https://www.murata.com/-/media/webrenewal/support/library/catalog/products/connector/o30e.ashx?la=en&cvid=20230202042145000000) and [test probe cable MXHS83QE3000](https://www.digikey.co.uk/en/products/detail/murata-electronics/MXHS83QE3000/1775923)

<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20RF%20chain.png">
<img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20RF%20chain.png" alt_text="RF test connector" width=400></a>

Finally the signal passes through a three element matching circuit and onto the antenna.

## RF Test Connector Analysis
When connecting an analyser to the RF test connector it was observed no RF output.  Upon further investigation it was found that the RF test connector is positioned in an unusual orientation; when the test probe is plugged into the RF test connector, the CC110L is disconnected and the test probe is connected to the antenna.


|Test probe disconnected|Test probe connected|
|---|---|
|<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector.png" alt_text="RF test connector" width=400></a>|<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector%20Probe.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector%20Probe.png" alt_text="RF test connector" width=400></a>|

Closely inspecting the RF test connector datasheet the orientation for signal in -> signal out can be observed by looking for the notch in the very centre part of the connector.  The notch indicates the input side of the connector, but in the Tado design the notch is oriented towards the antenna.

<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/RF%20Test%20Connector.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/RF%20Test%20Connector.png" alt_text="RF test connector" width=400></a>

One solution to improving the signal range might be to reverse the orientation of the test connector, and plug in an external dipole antenna.
using one of the test probe cables mentioned above along with the appropriate SMA gender changer to an 868MHz dipole antenna.

# CC110 Register Configuration
## SPI bus sniffing
To understand the configuration of the CC110L, there are two options:

1. Connect a logic analyser to the SPI interface between the CC110L and the STM32F411CEU6 host MCU.  Sniff the frames between the two devices, and using the datasheets figure out what the configuration registers are set to.
2. Connect a [TI CC-DEBUGGER](https://www.ti.com/tool/CC-DEBUGGER) to the SPI interface between the CC110L and the STM32F411CEU6 host MCU after the CC110L has been configured.  Use SmartRF Studio to read and analyse the configuration.

For both options the respective test points needed to be found.  For the second option STM32 would need to be taken out of circuit or held in reset so its SPI pins are put in a high impedance state.

## SPI bus test points
In order to use the CC Debugger or sniff the SPI bus, the CC Debugger user guide and CC110L datasheet were checked to determine the list of test points required.  It was found the R16L244BA is also on the same SPI bus as the CC110L so the CSn pin was added to the list to differentiate the data to/from each of the devices.

<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/CC%20Debugger%20to%20CC110L%20connection%20diagram.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/CC%20Debugger%20to%20CC110L%20connection%20diagram.png" alt_text="CC Debugger to CC110L Wiring Diagram" width=400></a>

Function | CC110L | STM32
-- | -- | --
SPI Serial Clock (SCK) | 1 | 15
SPI Chip Select (CS) | 7 | 14
SPI Master Out Slave In (MOSI) | 20 | 17
SPI Master In Slave Out (MISO) | 2 | 16
GDO2 / Debug Clock (DC) | 3 | 11 
GDO0 / Debug Data (DD) | 6 | 10
GND / VSS | 19 | 23 
VDD 3V3 | 4 | 24
nRESET | n/a | 7
R16L244BA CSn | n/a | 46?

The PCB was carefully reverse engineered to determine the test points needed to attach the logic analyser.  Using Powerpoint (!) to flip between layers, the traces were followed and coloured dots added to indicate respective trace vias between layers.  The following illustrations were drawn up to indicate the test point positions.

|Top side test points|Bottom side test points|
|---|---|
|<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20CC110L%20SPI%20Test%20Points%20-%20Top.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20CC110L%20SPI%20Test%20Points%20-%20Top.png" alt_text="CC110L Test Points PCB Top" width=400></a>|<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20CC110L%20SPI%20Test%20Points%20-%20Bottom.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20CC110L%20SPI%20Test%20Points%20-%20Bottom.png" alt_text="CC110L Test Points PCB Bottom" width=400></a>|


## Logic analyser
A Saleae logic analyser was used to capture the communication between the STM32F411CEU6 and CC1101 over the SPI interface.
The capture is located here: [CC110L SPI at power on with security.sal](https://github.com/sdegeorgio/Tado_Playground/blob/main/Logic%20Captures/CC110L%20SPI%20at%20power%20on%20with%20security.sal).

Looking through the capture it can be see that about 4 seconds, 278 milliseconds 700 microseconds the GDO (DD) pin of the CC110L stops toggling.  Its default configuration of this pin is to output CLK_XOSC/192, so at this point in the capture the IOCFG0 register is being configured.

It can be seen a burst write (0x40) is started followed to completion by 47 bytes, IOCFG0 (0x00) through to TEST0 (0x2E).  From this configuration the RF parameters in the next section were calculated.

The full register dump is:

Address | Register | Contents | Meaning
-- | -- | -- | --
0x00 | IOCFG2 | 0x04 | GD0 asserts when the RX FIFO has overflowed
0x01 | IOCFG1 | 0x2E | GD1 high impedance (3-state)
0x02 | IOCFG0 | 0x01 | Asserts when RX FIFO is filled at or above RX FIFO threshold or end of packet reached
0x03 | FIFOTHR | 0x03 | Threshold bytes in RX FIFO: 16, bytes in TX FIFO: 49
0x04 | SYNC1 | 0xD3 | Sync word high byte
0x05 | SYNC0 | 0x91 | Sync word low byte
0x06 | PKTLEN | 0x80 | Indicates packet length of packet for fixed packet length mode (not used)
0x07 | PKTCTRL1 | 0x04 | Status bytes appended to payload of packets, contains the RSSI and CRC OK
0x08 | PKTCTRL0 | 0x05 | CRC enabled + variable packet length mode
0x09 | ADDR | 0x00 | Use broadcast address
0x0A | CHANNR | 0x00 | Channel number, changed to 0x1A (26) later
0x0B | FSCTRL1 | 0x18 | 609.360 kHz IF frequency
0x0C | FSCTRL0 | 0x00 | No frequency offset applied
0x0D | FREQ2 | 0x21 |
0x0E | FREQ1 | 0x32 |
0x0F | FREQ0 | 0x76 | FREQ0 to FREQ2 sets base frequency of 863.125 MHz
0x10 | MDMCFG4 | 0xAA | Set channel bandwidth of 135.416 kHz
0x11 | MDMCFG3 | 0xF8 | Set data rate of 50 kbps
0x12 | MDMCFG2 | 0x13 | GFSK modulation + 30/32 sync word bits detected
0x13 | MDMCFG1 | 0x22 | 4x preamble bytes (minimum)
0x14 | MDMCFG0 | 0xF8 | 199.951 kHz channel spacing
0x15 | DEVIATN | 0x40 | 25.39kHz deviation to carrier for '0'/'1'
0x16 | MCSM2 | 0x07 | Default radio state machine
0x17 | MCSM1 | 0x3F | CCA: If RSSI below threshold unless currently receiving a packet + stay in RX after packet rx + stay in TX after packet tx
0x18 | MCSM0 | 0x08 | Startup time approximately 149 - 155 μs
0x19 | FOCCFG | 0x16 | Default settings
0x1A | BSCFG | 0x6C | Default settings
0x1B | AGCCTRL2 | 0x43 | Defaults other than 'the highest gain setting cannot be used'
0x1C | AGCCTRL1 | 0x40 | Default settings
0x1D | AGCCTRL0 | 0x91 | Default settings
0x1E | WOREVT1 | 0x87
0x1F | WOREVT0 | 0x6B
0x20 | WORCTRL | 0xFB
0x21 | FREND1 | 0x56
0x22 | FREND0 | 0x10
0x23 | FSCAL3 | 0xE9
0x24 | FSCAL2 | 0x2A
0x25 | FSCAL1 | 0x00
0x26 | FSCAL0 | 0x1F
0x27 | Not used | 0x41
0x28 | Not used | 0x00
0x29 | Reserved | 0x59
0x2A | Reserved | 0x7F
0x2B | Reserved | 0x3F
0x2C | TEST2 | 0x81
0x2D | TEST1 | 0x35
0x2E | TEST0 | 0x09

The logic capture did not appear to show any reference to setting of the PATABLE at address 0x3E for single byte write, or 0x7E for burst write of the two bytes.  The CC110L datasheet suggests the default power of 8.5dBm would be used, with PATABLE setting of 0xC6 and for multi-layer inductors used in the RF chain this could be pushed up to 10dBm.

**Note:** Perhaps we could modify the STM32 firmware to write this register as part of the register block above, although the range improvement may be negligible, every little helps.

# Over-The-Air Packet Sniffing
## RF Parameters
From the analysis in the previous section, here is a summary of the important configuration settings which can be used for sniffing packets OTA (over the air):

* Frequency: 863.125 MHz
* Bandwidth: 135.416 kHz
* Modulation: GFSK (Gaussian Frequency Shift Keying)
* Channel spacing: 199.951 kHz
* Deviation: 25.39kHz
* Bitrate: 49,987.79 bps
* Sync word bits: 30/32 
* Sync word 0xd3, 0x91
* 4 preamble bytes
* CRC enabled
* Data whitening: no (whitening not supported by CC110L)
* Packet Length: 16 bytes + 2 bytes status for RSSI and CRC
* Channel Number: 0
* Device Address: 0

At power on, a calibration is carried out across channels 0x00 (0) to 0x31 (49), then the channel is set to 0x1A (26).

With a channel spacing of 199.951 kHz, channel 26 would have a frequency of 26 x 0.199,951 + 863.125 = **868.323726 MHz**

It is likely that at first install of the Tado Internet Bridge this channel is automatically chosen based on a channel congestion assessment of the 868MHz frequency band.  The point being this could be different for each install and would need to be checked by others.

## Spectrum Analysis
Armed with the above RF parameters, a spectrum analyser with an 868MHz antenna was located a couple of meters from the Internet Bridge and used to check the RF energy on the air to confirm they match.

The following capture shows the Tado transmission at marker 1, at 868.33MHz and -46 dBm amplitude.  Note the double peak due to the frequency shifts caused by the GFSK modulation.  The other peak is generated by another device operating in the same band.  Note the amplitude of the unknown transmission is several dBs higher than the Tado suggesting Tado are nowhere near the 14dBm EIRP limit for the 868MHz band and performs poorly as a result.

<a href="https://github.com/user-attachments/assets/5273387a-3e3e-4eea-889b-d7457606349c"><img src="https://github.com/user-attachments/assets/5273387a-3e3e-4eea-889b-d7457606349c" alt="868 MHz spectrum" width="300"/></a>

Putting the spectrum analyser into zero span mode at 868.33 MHz, the Internet Bridge can be seen transmitting a series of frames.  The marker M1 measures the time delta of the preamble at 640us.  This works out at 32 bits / 4 bytes at 50kbps.  Marker M2 measures the time delta of the frame body, at 3ms works out at approximately 144 bits or 18 bytes.

<a href="https://github.com/user-attachments/assets/bcc3fad2-3127-410d-9f38-bd0fbfd1a97c"><img src="https://github.com/user-attachments/assets/bcc3fad2-3127-410d-9f38-bd0fbfd1a97c" alt="868.33 MHz zero span" width="300"/></a>

# Packet Sniffer Software
## Intro
TI provide two versions of their packet sniffer tool.  Version 1 (which is strangely at version 2.18.1) and version 2.  Both versions were tried, version 1 doesn't have direct Wireshark integration, but did successfully sniff packets.  Version 2 does have Wireshark integration but would not sniff packets; it didn't have such a flexible configuration interface as version 1 so assume sync word or other parameters doesn't match the Tado configuration.

A cheap CC1101 433MHz module from eBay was also tried using the [ccSniffer](https://github.com/studiofuga/ccSniffer) but with an 868MHz antenna fitted, but this didn't want to sniff any packets, with the assumption the 433MHz out of band filtering was too good!  If an 868MHz version is found then it can probably be made to work with a modified version of ccSniffer. 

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

## Working solution #2 TI PACKET SNIFFER 2
For this option the cheapest known working sniffer hardware appeared to be the [LAUNCHXL-CC1310](https://www.ti.com/tool/LAUNCHXL-CC1310), priced at £32.

This option is slightly more complicated to get running as sniffer firmware has to be modified and re-flashed.  I'll outline the steps to make the modifications.

### Tool install

Go to the [TI PACKET SNIFFER](https://www.ti.com/tool/PACKET-SNIFFER) page and scroll down to the downloads section.
* **PACKET-SNIFFER-2 — SmartRF Packet Sniffer 2 <--- This one**
* PACKET-SNIFFER — SmartRF™ Packet Sniffer 2.18.1

Download and install the PACKET-SNIFFER-2 — SmartRF Packet Sniffer 2 software.  The packet sniffer firmware source code for the Launchpad is installed as part of the software install.

Go to the [CCSTUDIO downloads](https://www.ti.com/tool/download/) page and download and install the latest v12x version.  Do NOT install the v20x series as this does not support CC13x0 devices or the sniffer firmware package.  During the install be sure to install the "Wireless Connectivity" package.

### Building the firmware

Project -> Import CCS Projects, click browse to the "C:\Program Files (x86)\Texas Instruments\SmartRF Tools\SmartRF Packet Sniffer 2\sniffer_fw" folder and click ok.

Right click on the project in the project explorer and click Properties.  Under the General section, choose the CC130F128 device, then click Apply & Close.  Do this for both Debug and Release configurations.
![image](https://github.com/user-attachments/assets/0f79c693-181a-4873-ab80-85f0b74d36ae)

As explained on the page [Migrating from CC1101](https://dev.ti.com/tirex/content/simplelink_cc13x0_sdk_2_20_00_38/docs/proprietary-rf/proprietary-rf-users-guide/proprietary-rf/cc1101-migration.html), the CC1310 uses some different default radio parameters to the CC110L / CC1101 and these must be changed to successfully sniff packets.

* Sync word - This must be changed in the RFProp0_cmdPropTx and RFProp0_cmdPropRx radio parameter structures to 0xD391D391.
![image](https://github.com/user-attachments/assets/450f98dd-1835-4f04-b019-f1bbcccc9354)

Finally, the firmware doesn't build without adding these two paths to the SDK into the Compiler #include search path.
![image](https://github.com/user-attachments/assets/ac3880c6-f3ec-46ac-b09a-336f2347406a)

At this point you should be able to build the project and flash it to the Launchpad.

### Pre-compiled firmware
To simplify things, a pre-built firmware image containing the updated sync word for the CC1310 is uploaded to this Github site here: <a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/OTA%20Sniffer/TI%20PACKET-SNIFFER%202/sniffer_fw_cc13x0lp_cc1101_syncword.hex">sniffer_fw_cc13x0lp_cc1101_syncword.hex</a>.  Use [TI's UNIFLASH version 8.8.1](https://www.ti.com/tool/download/UNIFLASH/8.8.1) to flash it to the CC1310 Launchpad.

Power cycle the launchpad once firmware has been flashed.

### Configuring Packet Sniffer 2
Follow TI's SmartRK Packet Sniffer 2 user guide to get Wireshark set up: [Getting Started](https://software-dl.ti.com/lprf/packet_sniffer_2/docs/user_guide/html/users_guide.html).

When SmartRF Packet Sniffer 2 is started the boxes "available" and "selected" should both display 1, indicating the CC1310 Launchpad has been detected with the sniffer firmware.

Follow the steps in this image to start a capture.
![image](https://github.com/user-attachments/assets/0a68d55f-6d78-43a0-b2ef-6016d8f38376)

You should now see Tado packets captured in Wireshark:
![image](https://github.com/user-attachments/assets/6e35f3d7-2753-4a04-ac68-f12448d91f84)

## Capture analysis

***
Teardown and analysis by Stephan de Georgio 2025.