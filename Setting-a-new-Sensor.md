# Setting a new Sensor

The temperature sensor that was implemented is a DS18B20. This sensor uses a One-Wire protocol, which allows to get the real temperature into the raspberry pi without adding any ADC reader, because it is already built in the sensor. The sensor can be configured to use 9, 10, 11, and 12 bits of resolution with the last value as the default one. 

First of all, the config.txt file needs to be modified in order to read the sensor