# Introduction
TI provide two versions of their packet sniffer tool.  Version 1 (which is strangely at version 2.18.1) and version 2.  Both versions were tried and the experience written up on the respective pages.

# TI Sniffer Version 1
Doesn't have direct Wireshark integration, but did successfully sniff packets.
Find instructions on the [TI-Packet-Sniffer-1-2.18.1](https://github.com/sdegeorgio/Tado_Hardware_Teardown/wiki/TI-Packet-Sniffer-1-2.18.1) page.

# TI Sniffer Version 2 (The best option)
Does have [Wireshark](https://www.wireshark.org/) integration but does not sniff packets with the default firmware as it doesn't have such a flexible configuration interface as version 1.  This means the sync word and other RF parameters cannot be made to match the Tado configuration without modifying the firmware.  My guide explains how to make the changes necessary, see the [TI-Packet-Sniffer-2](https://github.com/sdegeorgio/Tado_Hardware_Teardown/wiki/TI-Packet-Sniffer-2) page.

This sniffer method was used to figure out the frame layout as detailed on the [Tado-868-MHz-Link-Protocol](Tado-868-MHz-Link-Protocol) page.

# ccSniffer
A cheap CC1101 433MHz module from eBay was also tried using the [ccSniffer](https://github.com/studiofuga/ccSniffer) but with an 868MHz antenna fitted, but this didn't sniff any packets, with the assumption the 433MHz out of band filtering was too good!  If an 868MHz version is found then it can probably be made to work with a modified version of ccSniffer. 