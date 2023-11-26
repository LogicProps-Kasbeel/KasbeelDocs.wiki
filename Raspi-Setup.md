# Setup Installations
## Fix mouse wheel
At the end of the line in `/boot/firmware/cmdline.txt` add
```
usbhid.mousepoll=4
```