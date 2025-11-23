# Introduction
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
