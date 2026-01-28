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

## The Signal Range Fix
One solution to improving the signal range might be to reverse the orientation of the test connector, and plug in an external dipole antenna.
using one of the test probe cables mentioned above along with the appropriate SMA gender changer to an 868MHz antenna.

The test connector was removed and a replacement fitted ([Digikey part 490-4981-1-ND / Murata MM8130-2600RA2](https://www.digikey.co.uk/en/products/detail/murata-electronics/MM8130-2600RA2/1775922?s=N4IgTCBcDaICwE4AMBaRAOAjCgbCgdgCYgC6AvkA)) in the correct orientation, note the notch in the centre is now to the left side towards the CC110L:

<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector%20Probe%20Corrected.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20RF%20Test%20Connector%20Probe%20Corrected.png" alt_text="RF test connector reversed" width=300></a>

A test connector with 868MHz dipole antenna was connected and it was found the range of the device improved by a factor of about 50%!

<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20External%20Antenna%20Connected.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20External%20Antenna%20Connected.png" alt_text="RF test connector with antenna" width=400></a>
