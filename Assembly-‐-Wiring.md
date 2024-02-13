Once all the parts of the mothbox have been physically set into their correct places, it's time to electrically wire up the parts.
![1000056918](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/87e6cfa6-fcda-46e2-a6cb-c57e92827370)

# Materials 
You need:

* Red wire
* Black wire
* Wire snips
* 4 3-port lever nut connectors
* 2 4-port lever nut connectors
![1000056935](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/a6caa7e2-d38e-4d43-a88e-811d872cfa5d)

It's also useful to have a black and a red permanent marker on hand to label connections. 
* Black marker
*Red marker 
![1000056936](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/e8344ff9-10fa-484b-b834-b74a674aa569)

## Prepare Wires
You need to snip several wires. 

* 4 short red wires (10cm) (For reference, this is about as long as the raspberry pi)
* 2 short black wires (10cm)
* 1 long red wire (25cm) (for reference, this is about as long as the box is wide)
* 1 long black wire (25cm)
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/95d0cc78-2e19-4171-b439-d71029c566e0)
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/19118dc0-a16c-4793-98a3-f8e83ac89814)

![1000056931](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/facdab09-399c-4c92-aa1e-413415f81b0f)

## Connect 12V battery Wire
Your buck converters came with a handy DC barrel jack wire that has two free wires sticking out of it. 
Connect a 4-part lever nut to each wire:
![PXL_20240114_174024928](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/7941131c-92c8-4fd9-a1b5-102590ce046d)

You probably need to trim the wires on the DC barrel jack wire to make a better connection in the lever nut connectors
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/4da8e1e5-c9a3-40ed-9fd2-c21b3124895d)

It is helpful at this point to use markers to label the lever nuts BLACK or RED to help minimize confusion when wiring!
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/49fdce7c-25a4-4cce-85a1-33299d2059f3)



## Connect Buck Converter and Relays
### First Relay
Send one short BLACK wire from the lever nut to the - NEGATIVE side of the buck converter
![PXL_20240114_192518238](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/8bee5d03-8f53-4fe9-9dec-b16cc3a8fca9)

Take one short RED wire from the + positive side of the buck converter and send it to the closest hole in the closest relay.
![PXL_20240114_192537821](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/4da70fee-d0a2-441d-a1b4-213a3622e3c5)

Make one short RED wire go from the middle hole of that same relay to the red wire lever nut

These are the connections that let us programmatically turn on and off the buck converter

![PXL_20240114_175339544](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/64efcf30-502a-4f25-a9d5-6e481d211378)

## Connect Ring Lights
### Middle Relay


# Connect external USB (Part 1)


![PXL_20240116_024534509](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/f66b8b96-8332-4456-b3e3-e50b0e306a67)

![PXL_20240116_024715697](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/7e491a14-2bd6-4e22-a0d0-3e4eb11e5eca)

![PXL_20240116_024752498](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/aa87409e-8d5a-417d-adf1-8ed805fe0275)

![PXL_20240116_024811136](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/e2bd0639-1641-452e-8f1e-457f65a8f506)

![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/f308bc6c-0701-4330-8809-271080e11202)

![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/1fda8107-9063-43e8-8d62-3776d89fbd4f)


# Connect Battery

Finally we make all the final connections by just plugging in the wires to the battery pack.

The USB cable plugs into the pi juice. When the power is on, the pi juice should light up a blue LED that shows it is being charged.
![PXL_20240116_025437777](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/3ac6cc03-7d09-486d-8ce5-c47c519e2cc5)

next you can lock the battery into the main plate
![PXL_20240116_025543815](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/14f2d2b7-6549-4436-96c1-42d546881189)

Then you can plug the barrel jack into the OUT hole of the battery
![PXL_20240116_025602775](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/c5d762df-7470-425b-ba2e-f80fc18b4fba)
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/f66b33e7-2c85-4965-b0d1-5ac9f56a93d8)

Slide the whole chassis into the clear box
![PXL_20240116_030457694](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/1bc233b6-105d-455e-9c79-28049c609575)


# Connect external USB (Part 2)

get an old USB cable

![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/5e8da6bb-c815-445e-9cf0-3d13658843a1)

chop off the end
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/34d0147f-442b-4bb1-a1fd-18b96180c8b7)
Strip the ends so they can connect to a lever nut later.
Plug this end into the USB buck converter
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/a5920662-f25f-46a3-b052-0dad74e1ea2b)

now you will connect this to the external USB socket
![image](https://github.com/Digital-Naturalism-Laboratories/Mothbox/assets/742627/4fa944d0-a59a-43a5-81f1-cf3e7af22cbc)






