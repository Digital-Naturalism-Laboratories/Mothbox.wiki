Use Win32disk imager to create a img file of your raspberry pi image

use pishrink to shrink the file
https://sigkillit.com/2022/10/13/shrink-a-raspberry-pi-or-retropie-img-on-windows-with-pishrink/
c:/RPI/ is where our images are stored

cd /mnt/c/rpi
sudo ./pishrink.sh retropie48.img

that shrinks it

then use win32 disk imager to put the image on a fresh SD card (can be different sizes too!)

![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/caee452a-fef6-45ab-bd17-b40850fbc59d)
