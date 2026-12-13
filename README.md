## Debrick

Open-source software for Windows, which allows you to flash the camera  in a few clicks, without using the command line and any additional programs (like PuTTY, Tftpd64, python, etc.)

Currently supported SoCs: Goke GK7205V200/210, Goke GK7205V300, HiSilicon Hi3516CV610-20S (CV613)

Originally created to simplify and automate camera flashing without a CLI, this tool can also be used to dump flash memory, recover bricked or password-locked cameras, and write [OpenIPC](https://openipc.org/) binary files.

You can download debrick tool [here](https://github.com/OpenIPC/debrick/releases/tag/latest).

### How to use 

![](connection.jpg)

Run the program, follow the [video](https://www.youtube.com/watch?v=WQcVlOOUAro&t=111s) instructions from the [telkam](https://t.me/telkamInfo) project.

### Notes 

Don't forget to reboot your device after flashing.

After flashing the OpenIPC binary file, you may need to reboot the device several times, and maybe use PuTTY to install the correct partitions ("run setnor16m"), follow the guide from OpenIPC.

### Technical support and donations

Please **_[support our project](https://openipc.org/support-open-source)_** with donations or orders for development or maintenance. Thank you!

