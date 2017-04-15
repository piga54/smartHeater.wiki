# Hardware

## Components

Besides the Raspberry Pi, the components that were implemented are listed as follows:

* Solid State Relay, Zero Cross, Surface Mount SCR, 280 V rms Maximum Load 
* Kettle
* Waterproof temperature Sensor, DS18B20
* PCB

The Solid State relay was connected to the kettle. Whenever the relay receives DC power from 3-32 Volts the kettle is turned on, otherwise remains off. That means, raspberry signals can control the relay, and therefore the kettle. This connection can be seen in the next image.

The PCB can be shown in the following image.

## Connection
 
The connection among the relay, raspberry Pi, and sensor is explained in the following image. The PCB basically works as a black box for inputs and outputs, and make connections safe.

