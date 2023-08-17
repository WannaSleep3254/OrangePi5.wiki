# Install
## Utility
Usage | Name | Link
------ | ------ | ------
**Fomat Disk**| SD Card Formatter | [[링크](https://www.sdcard.org/downloads/formatter/)]  
**write Disk**| Win32 Disk Imager | [[링크](https://win32diskimager.org/)]

## Boot for SD Card
1. format SD card
2. Download OS image (*.iso)
3. write OS Iamge to SD card
4. 
## Boot for NVME SSD


# SWAP memory
https://www.youtube.com/watch?v=rFThevJKU10
1. check swap-memory
``` bash
free -h
swapon --show
```
2. change zram-config
```Bash
nano /etc/default/orangepi-zram-config 
```
3. reboot & check swap-memory
```Shell
reboot 
free -h
swapon --show
```










