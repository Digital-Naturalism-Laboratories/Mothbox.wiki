
# Basics
The current basic mothbox image loads up a Raspberry pi instance. If you are logged into it (via the standard 
User: pi
Pass: gimmemoths

you will see a normal pi operating system desktop with a cool moth background. There is one folder on the desktop called "Mothbox" with everything you need inside it. There are scripts and picture storage and logs that get recorded when the mothbox automatically runs the scripts.
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/84df58d6-3092-477c-ada5-8808b75e384d)

# Turning the Mothbox on and Off
Because the Pijuice is connected, you cannot simply turn the Pi of the mothbox on and off by just removing power.  Instead, near the charging light on the pijuice, there is a small button. 
- Press it once to turn ON
- Hold it for more than 20 seconds to turn OFF

# Modifying Camera Settings
You can tweak many of the values of the photos you take like a normal manual camera.

Inside the MOTHBOX folder o the desktop, you will find a script called, "TakePhoto.py"
If you open this script in an editor, and scoll down, you will find the line that actually sets the camera controls.

`picam2.set_controls({"AnalogueGain": 2.0,"AeEnable": False,"AwbEnable": False,"AwbMode": controls.AwbModeEnum.Tungsten, "ExposureTime": 9000,"LensPosition": 7.6})`

Tweak these values to change things like exposure time, gain, and focus (lensposition)
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/c745b4ff-5e3e-47ad-93fe-50a0a836e1fb)

Then you can always run these scripts by pressing the big "Run" button in Thonny to test them out!


# Modifying Wakeup Times
Note: If you cloned and image, and you load it into the pi, it will not start auto-matically waking up because the PiJuice has not yet been initialized. For instance here is what the "Pijuice settings" look like from a freshly cloned image put into a new mothbox. See how the Wakeup alarm has not yet been enabled?
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/9828b7fe-ed40-44a5-8915-85811e7a6784)

For right now one option is to go into the new RPI, go to Pimenu->Preferences-> PiJuice Settings
then go to the "Wakeup Alarm" tag

Set your wakeup alarm to the schedule you want.

For instance if you wanted the Pi to wakeup every day at UTC 18:30 you would need to set up the tag like this:
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/abf037d9-d33f-4a7b-bed5-ed69aa7c365a)

Make sure to check "Every Day" , mark the hour as 18, and mark the minute as 30.


then click SET ALARM and check WAKEUP ENABLED, and the hit "APPLY"

If there are multiple times you want to make the Mothbox Run, you can just set these times separated by a semi colon

for instance, here's an example with the mothbox set for a basic nightly agenda of turning on at 8pm, 10pm, 12am, and 3am
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/3459c28e-39f6-456b-a124-79f820c5e36c)

Note how all those times are shifted by 5 hours because of the difference in Panama and UTC time zones

# Debugging Cron
if you want to stop cron jobs from running you can disable cron via 
```
service cron stop
```
or re-enable via
```
service cron start
```

