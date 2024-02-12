Here's how to load a completely fresh version of raspberry pi OS onto a device

# Flashing the SD card
Open Raspberry Pi Imager

Choose: Raspberry Pi OS 32 Bit
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/eb05a6c1-2faf-4008-b6b2-fe04a2717f05)
choose your SD card

Then press the little settings icon and make the following settings

hostname: mothboxstation
username: pi
password: gimmemoths  (or whatever you want)

under CONFIGURE WIRELESS LAN
for SSID put the exact name of your wifi
and enter the password next
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/b10a8494-00ac-4fbd-8812-25cdae26f91f)
hit save

next hit WRITE
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/e227e14f-e225-4bd4-aed0-3147c1704aa5)

and the image will start loading onto your pi

# logging into your pi via wifi

load the SD card into your pi
wait about a minute for it to boot up

now go to a windows computer and hit the windows button

type
CMD  hit enter

you will see a command prompt

type:
ssh pi@mothbox.local
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/f76bc1c1-d40b-4d85-88bc-366c55c43317)


after just a second or two, it should find your pi and ask for the password

enter the password, hit enter



