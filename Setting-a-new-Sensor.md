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


