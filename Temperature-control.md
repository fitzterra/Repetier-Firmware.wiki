## Measuring temperatures

Before we can control the temperature, we need to measure it. We can use special chips for temperature reading. The most common method used in the RepRap community is to use a ([NTC thermistor](http://en.wikipedia.org/wiki/Thermistor). With the help of of the circuit shown below, the AVR can measure a voltage, which depends on the used resistors and the temperature at the thermistor.

![Schematic: Thermistor](https://github.com/repetier/Repetier-Firmware/raw/master/doc/images/schthermistor.png)

So how does it work? For a long and good description read [nopheads excellent article](http://hydraraptor.blogspot.com/2007/10/measuring-temperature-easy-way.html). The short version is, the NTC changes its resistance. Using a NTC means, with increasing temperature the resistance drops. This causes the measured voltage to change. With the full circuit, we end with the formula:

V<sub>Measured</sub> = V<sub>Ref</sub>*R<sub>S</sub> / (R<sub>S</sub>+R<sub>2</sub>)

If you have no resistor R<sub>1</sub>, R<sub>S</sub> = R. If you have, then

R<sub>S</sub> = R * R<sub>1</sub> / (R+R<sub>1</sub>)

After knowing how to convert a temperature into a voltage, how do we get this into the firmware? The current Arduino generation uses AVR controller with a resolution of 10 bit. The voltage is converted into a number between 0 for ground and 1023 for V<sub>Ref</sub>, which is normally 5V. The new XMega AVR controller have a resolution of 12 bit, resulting in values from 0 to 4095. To be ready for the future, the firmware adds 4 readings for a temperature calculation, resulting in a range from 0 to 4092. From this value, the firmware must compute the temperature at the thermistor. So far, so good. Unfortunately, the voltage-temperature-curve is nonlinear and differs for every thermistor type. Even different 100K thermistors have different curves. As a solution, the firmware uses a lookup table from which it interpolates temperatures between given values. 

For a better understanding, lets have a look at one of these tables:

`#define USER_THERMISTORTABLE0  {\`<br/>
`  {1*4,864*8},{21*4,300*8},{25*4,290*8},{29*4,280*8},{33*4,270*8},{39*4,260*8},{46*4,250*8},{54*4,240*8},{64*4,230*8},{75*4,220*8},\`<br/>
`  {90*4,210*8},{107*4,200*8},{128*4,190*8},{154*4,180*8},{184*4,170*8},{221*4,160*8},{265*4,150*8},{316*4,140*8},{375*4,130*8},\`<br/>
`  {441*4,120*8},{513*4,110*8},{588*4,100*8},{734*4,80*8},{856*4,60*8},{938*4,40*8},{986*4,20*8},{1008*4,0*8},{1018*4,-20*8}	}`

For those with little C experiance: The define must be in one line, which isn't very readable. So to break it into different lines, append a backslash at the end of the line, to indicate that the line continues in the following line.

## Controlling temperature
