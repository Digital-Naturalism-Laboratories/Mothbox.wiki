# Turning the Mothbox on and Off
Because 
#Modifying Camera Settings
You can simply tweak many of the values of the photos you take 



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