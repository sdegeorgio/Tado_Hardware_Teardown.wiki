# PCB Photos
Pulling it apart you can see the following:


| Top side             |  Bottom side |
|---|---|
| <a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20-%20PCB%20top%201.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20-%20PCB%20top%201.png" alt="PCB top side" width="300"></a> | <a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20bottom%201.png"><img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20bridge%20PCB%20-%20bottom%201.png" alt="PCB top side" width="300"></a> |

The hardware consists of:

* [STM32F411CEU6 ](https://www.st.com/resource/en/datasheet/stm32f411ce.pdf)microcontroller
* [TI CC110L ](https://www.ti.com/lit/ds/symlink/cc110l.pdf)RF interface tuned to 868MHz
* [ENC28J60-I/ML](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39662e.pdf) 10BASE-T Ethernet controller / MAC / PHY
* [MFI337S3959](https://www.win-source.net/products/detail/infineon-technologies/mfi337s3959.html) Marked 932 3959 2227 is an Apple HomeKit security co-processor by Infineon which stores the Internet Bridge HomeKit certificate
* [MX25R1635F](https://www.macronix.com/Lists/Datasheet/Attachments/8702/MX25R1635F,%20Wide%20Range,%2016Mb,%20v1.6.pdf) Marked R16L 244BA is a 16Mb (2 MByte) Macronix SPI NOR flash memory.

# Hardware block diagram
<a href="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20Block%20Diagram.png">
<img src="https://github.com/sdegeorgio/Tado_Playground/blob/main/img/Internet_bridge/Tado%20Internet%20Bridge%20-%20Block%20Diagram.png" alt_text="Internet bridge block diagram" width=600></a>
