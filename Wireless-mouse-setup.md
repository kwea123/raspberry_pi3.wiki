# Problems

If the mouse is too slow, do the following :
```
sudo nano /boot/cmdline.txt
```
Go to the end of the line and type
```
usbhid.mousepoll=0
```
Save and exit, then
```
sudo reboot
```
