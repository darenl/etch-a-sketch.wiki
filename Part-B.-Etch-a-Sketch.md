## 1. Describe which sensors you are using as inputs and why.

I am using potentiometers as the sensors for the input.

## 2. In what format does the server expect the X & Y values from the Arduino?

The server expects the X & Y values to be in a String, with the values separated by a comma, i.e. 'X-val,Y-val'.

## 3. What else does the Arduino need to do? The sensorCode folder has an almost working example.

The arduino needs to read take the values from the potentiometers and convert the values into the proper format. Then it must print the values to the Serial monitor. It must also make sure the baud rate for the Serial monitor is 115200 so that the Raspberry Pi can receive them.

## 4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?

The X & Y values must be within the dimensions of the screen otherwise they will not appear on the drawing context if the values exceed the width or height.

## 5. How often do you need to be sending data from the Arduino?

I send the data from the Arduino to the Raspberry Pi every 200 milliseconds.

## 6. Include a copy of the Arduino code, and a copy of your Server and client side code.