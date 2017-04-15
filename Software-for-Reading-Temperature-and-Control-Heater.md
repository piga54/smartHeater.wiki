# Software for Reading Temperature and Control Heater
This documentation will explain how the software reads the temperature from the sensor (DS18B20) and send signals to heater to control the water temperature. 
## Reading Temperature
In window.cpp file, the function `double test (double *a)` is used to read temperature from sensor. 
## Control Heater
The function `timerEvent( QTimerEvent * )` is used to plot temperature and control heater. 

First, using `double inVal =test(&a);` to put temperature value from the function `double test (double *a)` to a variable "inVal", then plot the value in graph, every input will make the curve move one step to left side. Therefore, the temperature can be plotted in real time.

Afterwards, to send signals to heater, the [WiringPI library](http://wiringpi.com/) should be set up and GPIO 18 is for output. Then, use "if...else" statement to compare the current water temperature and aimed temperature. For instance, a user wants to use water of 40 degrees, when choosing this option, the current temperature, which equals to "inVal", is compared with 40. If it is less than 40 degrees, using `digitalWrite(1,1);` to send turn on signal to the heater. If not, using `digitalWrite(1,0);` to turn off the heater.