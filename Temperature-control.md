## Measuring temperatures

Before we can control the temperature, we need to measure it. We can use special chips for temperature reading. The most common method used in the RepRap community is to use a ([NTC thermistor](http://en.wikipedia.org/wiki/Thermistor). With the help of of the circuit shown below, the AVR can measure a voltage, which depends on the used resistors and the temperature at the thermistor.

![Schematic: Thermistor](https://github.com/repetier/Repetier-Firmware/raw/master/doc/images/schthermistor.png)

## Controlling temperature
