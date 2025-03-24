# Introduction

Welcome to the Tado_Playground wiki!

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

# RF and Antenna path
The 868MHz antenna is a compact [helical antenna developed by TI](https://www.ti.com/lit/an/swra416/swra416.pdf). By the datasheet's own admission, the efficiency is poor which ensures the range of the Internet Bridge device is less than it could be had a less space constrained design been used.
The differential RF output of the CC1101L, pins 12 and 13 feed a balun to provide a single ended feed to the antenna.  The RF signal passes through an insert-to-break connector which could be either:

* [Murata MM8130-2600 SWF connector](https://www.murata.com/-/media/webrenewal/support/library/catalog/products/connector/o30e.ashx?la=en&cvid=20230202042145000000) and [test probe cable MXHS83QE3000](https://www.digikey.co.uk/en/products/detail/murata-electronics/MXHS83QE3000/1775923)
* [I-Pex MHF®-SW23](https://www.i-pex.com/sites/default/files/downloads/pdf/CATALOG_MHF-SW23_PLUG_E.pdf) from [Digikey](https://www.digikey.co.uk/en/products/detail/i-pex/20549-001E/22108821) and [probe 90582-0300](https://www.digikey.co.uk/en/products/detail/i-pex/90582-0300/25819269?s=N4IgTCBcDaIJwAYCsAOMBaBBmBCQF0BfIA)

<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20RF%20chain.png">
<img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20RF%20chain.png" alt_text="RF test connector" width=400></a>

Finally the signal passes through a three element matching circuit and onto the antenna.

# RF Test Connector Analysis
When connecting an analyser to the RF test connector it was observed no RF output.  Upon further investigation it was found that the RF test connector is positioned in an unusual orientation; when the test probe is plugged into the RF test connector, the CC110L is disconnected and the test probe is connected to the antenna.

**Note:** This could be because the Murata cable was used and the connector is actually I-Pex.

|Test probe disconnected|Test probe connected|
|---|---|
|<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector.png" alt_text="RF test connector" width=400></a>|<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector%20Probe.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector%20Probe.png" alt_text="RF test connector" width=400></a>|

One solution to improving the signal range might be to reverse the orientation of the test connector, and plug in an external dipole antenna.
using one of the test probe cables mentioned above along with the appropriate SMA gender changer to an 868MHz dipole antenna.

# Packet sniffing
To understand the configuration of the CC110L, there are two options:

1. Connect a logic analyser to the SPI interface between the CC110L and the STM32F411CEU6 host MCU.  Sniff the frames between the two devices, and using the datasheets figure out what the configuration registers are set to.
2. Connect a [TI CC-DEBUGGER](https://www.ti.com/tool/CC-DEBUGGER) to the SPI interface between the CC110L and the STM32F411CEU6 host MCU after the CC110L has been configured.  Use SmartRF Studio to read and analyse the configuration.

For both options the respective test points needed to be found.  For both options the STM32 would need to be taken out of circuit or held in reset so its SPI pins are put in a high impedance state.

# Logic analyser
Logic analyser capture of STM32F411CEU6 to CC1101 SPI interface.
RF Parameters
Frequency band: 868MHz
Bandwidth: