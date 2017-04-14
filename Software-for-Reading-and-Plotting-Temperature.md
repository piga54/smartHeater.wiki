# Software for Reading Temperature
This documentation will explain how the software reads the temperature from the sensor (DS18B20) and plot it in real time. 
## Reading Temperature
In window.cpp file, the function `double test (double *a)` is used to read temperature from sensor.
## Plotting Temperature
The function `timerEvent( QTimerEvent * )` is used to plot temperature and control heater.