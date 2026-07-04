# Introduction
For this option the cheapest known working sniffer hardware appeared to be the [LAUNCHXL-CC1310](https://www.ti.com/tool/LAUNCHXL-CC1310), priced at £32.

This option is slightly more complicated to get running as sniffer firmware has to be modified and re-flashed but I have included a pre-compiled version.  I'll outline the steps to make the firmware changes needed.

# Tool install

Go to the [TI PACKET SNIFFER](https://www.ti.com/tool/PACKET-SNIFFER) page and scroll down to the downloads section.
* **PACKET-SNIFFER-2 — SmartRF Packet Sniffer 2 <--- This one**
* PACKET-SNIFFER — SmartRF™ Packet Sniffer 2.18.1

Download and install the PACKET-SNIFFER-2 — SmartRF Packet Sniffer 2 software.  The packet sniffer firmware source code for the Launchpad is installed as part of the software install.

Go to the [CCSTUDIO downloads](https://www.ti.com/tool/download/) page and download and install the latest v12x version.  Do NOT install the v20x series as this does not support CC13x0 devices or the sniffer firmware package.  During the install be sure to install the "Wireless Connectivity" package.

# Building the firmware

Project -> Import CCS Projects, click browse to the "C:\Program Files (x86)\Texas Instruments\SmartRF Tools\SmartRF Packet Sniffer 2\sniffer_fw" folder and click ok.

Right click on the project in the project explorer and click Properties.  Under the General section, choose the CC130F128 device, then click Apply & Close.  Do this for both Debug and Release configurations.
![image](https://github.com/user-attachments/assets/0f79c693-181a-4873-ab80-85f0b74d36ae)

As explained on the page [Migrating from CC1101](https://dev.ti.com/tirex/content/simplelink_cc13x0_sdk_2_20_00_38/docs/proprietary-rf/proprietary-rf-users-guide/proprietary-rf/cc1101-migration.html), the CC1310 uses some different default radio parameters to the CC110L / CC1101 and these must be changed to successfully sniff packets.

* Sync word - This must be changed in the RFProp0_cmdPropTx and RFProp0_cmdPropRx radio parameter structures to 0xD391D391.
![image](https://github.com/user-attachments/assets/450f98dd-1835-4f04-b019-f1bbcccc9354)

Finally, the firmware doesn't build without adding these two paths to the SDK into the Compiler #include search path.
![image](https://github.com/user-attachments/assets/ac3880c6-f3ec-46ac-b09a-336f2347406a)

At this point you should be able to build the project and flash it to the Launchpad.

## Pre-compiled firmware
To simplify things, a pre-built firmware image containing the updated sync word for the CC1310 is uploaded to this Github site here: <a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/OTA%20Sniffer/TI%20PACKET-SNIFFER%202/sniffer_fw_cc13x0lp_cc1101_syncword.hex">sniffer_fw_cc13x0lp_cc1101_syncword.hex</a>.  Use [TI's UNIFLASH version 8.8.1](https://www.ti.com/tool/download/UNIFLASH/8.8.1) to flash it to the CC1310 Launchpad.

Power cycle the launchpad once firmware has been flashed.

# Configuring Packet Sniffer 2
Follow TI's SmartRK Packet Sniffer 2 user guide to get Wireshark set up: [Getting Started](https://software-dl.ti.com/lprf/packet_sniffer_2/docs/user_guide/html/users_guide.html).

When SmartRF Packet Sniffer 2 is started the boxes "available" and "selected" should both display 1, indicating the CC1310 Launchpad has been detected with the sniffer firmware.

Follow the steps in this image to start a capture.
![image](https://github.com/user-attachments/assets/0a68d55f-6d78-43a0-b2ef-6016d8f38376)

You should now see Tado packets captured in Wireshark:
![image](https://github.com/user-attachments/assets/6e35f3d7-2753-4a04-ac68-f12448d91f84)

Head over to the [Tado 868MHz Packet Wireshark Dissector](Tado-868MHz-Wireshark-dissector) for work completed so far on packet sniffing.