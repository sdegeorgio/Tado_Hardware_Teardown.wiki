# Introduction

TI provide two versions of their packet sniffer tool.  Version 1 (which is strangely at version 2.18.1) and version 2.  Both versions were tried, version 1 doesn't have direct Wireshark integration, but did successfully sniff packets.
Version 2 does have Wireshark integration but does not sniff packets with the default firmware; it doesn't have such a flexible configuration interface as version 1 which means the sync word and other RF parameters cannot be made to match the Tado configuration without modifying the firmware.  This guide explains how to make the changes necessary.

A cheap CC1101 433MHz module from eBay was also tried using the [ccSniffer](https://github.com/studiofuga/ccSniffer) but with an 868MHz antenna fitted, but this didn't sniff any packets, with the assumption the 433MHz out of band filtering was too good!  If an 868MHz version is found then it can probably be made to work with a modified version of ccSniffer. 