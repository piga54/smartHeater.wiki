# Setting a new Sensor

## Modify config.txt file
First of all, the config.txt file needs to be modified in order to read the sensor.

```
cd /boot/config.txt
sudo -s
nano config.txt
```
Add the following line at the end of the file:

```
dtoverlay=w1-gpio
```
Exit the file and save changes.

## Connect sensor to raspberry Pi

Connect the sensor as it is described:

1. Connect GPIO GND (Pin 6) on the Pi to the negative rail on A breadboard and connect GPIO 3.3V (Pin 1) on the Pi to the Positive rail on the breadboard.
2. Plug the DS18B20 into your breadboard, ensuring that all three pins are in different rows.
3. Connect DS18B20 GND (Pin 1) to the negative rail of the breadboard.
4. Connect DS18B20 VDD (Pin 3) to the positive rail of the breadboard.
5. Place a 4.7kΩ resistor between DS18B20 Data(Pin 2) and the positive rail.
6. Finally, connect DS18B20 Data [Pin 2] to GPIO 4 [Pin 7] with a jumper wire.

Connections between the raspberry Pi and the DS18B20 sensor:
![Connections](http://reuk.co.uk//OtherImages/raspberry-pi-ds18b20-connections.jpg)

## Programming

In the terminal, write the following code:

```
sudo modprobe w1-gpio
sudo modprobe w1-therm
cd /sys/bus/w1/devices/
ls
```

After those lines, the name's device should be visible as a format **28-xxxxxxxxxxxx**. For instance, the project sensor is *28-001522141bee*. The user must go to the folder device:

```
cd 28-001522141bee
```

The sensor periodically writes to the *w1_slave* file, so we simply use the cat command to read it.

```
cat w1_slave
```

This displays the following two lines of text. The output **t=** shows the temperature in degrees Celsius. A decimal point is needed after the first two digits in order to get a right reading, this is an important consideration for the project program. The temperature reading for this example is 24.125 degrees Celsius.

```
72 01 4b 46 7f ff 0e 10 57 : crc=57 YES
72 01 4b 46 7f ff 0e 10 57 t=24125 
```
