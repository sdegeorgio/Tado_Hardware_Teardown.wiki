To build the packet sniffer following these steps:
* Follow the Wireshark build instructions here to make a complete Wireshark build.  [https://www.wireshark.org/docs/wsdg_html_chunked/ChSetupWindows.html](https://www.wireshark.org/docs/wsdg_html_chunked/ChSetupWindows.html)
* Download the win64 libs zip file matching your Wireshark version (e.g., wireshark-win64-libs-4.2.zip) from [https://www.wireshark.org/download/automated/win64/](https://www.wireshark.org/download/automated/win64/), and extract it to C:\Development\wireshark-libs
* Extract ti-rpi-wireshark-dissector-plugin-1.8.0-source to C:\Development\wireshark-libs\wireshark\plugins\epan\
* Open x64 Native Tools Command Prompt for VS 2022
```
mkdir wsbuild64
cd wsbuild64
set WIRESHARK_BASE_DIR=C:\Development\wireshark-libs
cmake -G "Visual Studio 17 2022" ..\wireshark
msbuild Wireshark.sln /m /p:Configuration=RelWithDebInfo /p:Platform=x64
```
The build will now complete and the new wireshark.exe will include the TI plugin and will be located here: C:\Development\wsbuild64\run\RelWithDebInfo
