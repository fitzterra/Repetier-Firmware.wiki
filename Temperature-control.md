## Measuring temperatures

Before we can control the temperature, we need to measure it. We can use special chips for temperature reading. The most common method used in the RepRap community is to use a ([NTC thermistor](http://en.wikipedia.org/wiki/Thermistor). With the help of of the circuit shown below, the AVR can measure a voltage, which depends on the used resistors and the temperature at the thermistor.

![Schematic: Thermistor](https://github.com/repetier/Repetier-Firmware/raw/master/doc/images/schthermistor.png)

So how does it work? For a long and good description read [nopheads excellent article](http://hydraraptor.blogspot.com/2007/10/measuring-temperature-easy-way.html). The short version is, the NTC changes its resistance. Using a NTC means, with increasing temperature the resistance drops. This causes the measured voltage to change. With the full circuit, we end with the formula:

V<sub>Measured</sub> = V<sub>Ref</sub>*R<sub>S</sub> / (R<sub>S</sub>+R<sub>2</sub>)

If you have no resistor R<sub>1</sub>, R<sub>S</sub> = R. If you have, then

R<sub>S</sub> = R * R<sub>1</sub> / (R+R<sub>1</sub>)

## Controlling temperature
