# ECE 387 Final group Project report
By Rui Yang, Zhilong Yu, Yuxi Lu, Mingshuai Song
## project description
Our team assembled a device that can detect the presence of temperature and humidity, air pressure, air pollution, smoke, flammable gases and light. And use LCD to display data, in addition we installed buzzer, LED and four buttons. The first and second blue buttons change what we measure, and you can choose a different number of pages to measure the index you want. The third red button means power on, and the fourth white button means power off. Through the video, we can clearly observe that when we change the surrounding environment, the data of the LCD is also changing, accompanied by the flashing of the LED lights and the sound of the buzzer. This device can help us play a big role in our lives. We can judge the quality of the surrounding air through LCD data, and even we can use it to judge whether there are dangerous gases in the air, such as combustible gases. In addition, we can also use this device to judge whether the index in the air meets certain specific standards. And I think this device can also help us prevent air pollution in time, when the air pollution index is greater than a certain value, this device will remind people the recent conditions.


## Components Required:
* Arduino R3 board * 1
<img width="242" alt="image" src="https://user-images.githubusercontent.com/98713408/168375360-67dcc08b-d7b6-4c2c-90bc-1ab6119f0f8b.png">


* Passive buzzer * 1
<img width="161" alt="image" src="https://user-images.githubusercontent.com/98713408/168375410-1284e928-21be-4af3-a1ae-2cb84ff74011.png">


* Jumper wires
<img width="254" alt="image" src="https://user-images.githubusercontent.com/98713408/168375476-c4c60e10-4b8b-4824-8db7-1b7f39b84284.png">


* LCD * 1
<img width="237" alt="image" src="https://user-images.githubusercontent.com/98713408/168408450-52d714ea-6f12-4a66-b539-3ed5a5bdee4e.png">

* Humidity sensor * 1
<img width="258" alt="image" src="https://user-images.githubusercontent.com/98713408/168408495-9eb74a76-be82-4368-8a09-8a7ed528da7b.png">

* MQ-2 Gas sensor
<img width="256" alt="image" src="https://user-images.githubusercontent.com/98713408/168408539-8b0c18da-3a3a-43a3-b64f-ea3c104f1aa5.png">

* 
<img width="425" alt="image" src="https://user-images.githubusercontent.com/98713408/168407998-95530381-c444-4e27-ae87-0dfd5aa079ac.png">


## Key function of the design
We live in an environment amid air under a certain temperature and humidity. When the
temperature is between 18 and 23 degrees Celsius, and humidity is about 45-65%RH, we feel
comfortable, while plants live well under 22-32℃ and 60-80%RH. It is important to keep a good
environment for human and other creatures. Therefore, every government on the earth invests
great quantity of manpower and financial resources in detecting and studying the environment. An effective method is to build a weather station. It can be a portal one, high-precision station, or
one on the highway, in the forest and on the campus. This weather box kit, or indoor environment monitoring kit, is suitable for beginners for
Arduino, environment enthusiasts and geeks. It can not only detect basic values like temperature
and humidity, but also air pressure, air pollution index, smog, flammable gas, and light existence. A large screen LCD12864 is included to print data, more modules like button, RGB LED, and
buzzer added too. A variety of tutorials are provided for you to easily learn about Arduino. Software and hardware are both involved in this kit, which features:
1. Detection of ambient temperature: 0-50 ℃ (±2)
2. Detection of ambient humidity: 20-90%RH (±5%RH)
3. Detection of liquefied gas, butane, propane, methane, alcohol, hydrogen, smog, etc. 4. Detection of light existence
5. Alarm with buzzer
6. Alert by RGB LED
7. Detection of dust concentration
8. Detection of air pressure (300-1100hPa)
9. Button control of data display by

## frame of design
<img width="295" alt="image" src="https://user-images.githubusercontent.com/98713408/168408894-7df34276-0747-4cb8-9e93-249cf6824d69.png">

## Circuit
Here is the breadboard layout. 
![AdeeptWeatherBox-](https://user-images.githubusercontent.com/98713408/168407719-88848d9e-ae5b-4479-9182-3ac25ea01a76.jpg)

## Technological details
The Uno board can be powered via the USB connection or with an external power supply. The power source is selected automatically. External (non-USB) power can come either from an AC-to-DC adapter (wall-wart) or battery. The
adapter can be connected by plugging a 2.1mm center-positive plug into the board's power jack. Leads from a battery can be inserted in the GND and Vin pin headers of the POWER connector. The board can operate on an external supply from 6 to 20 volts. If supplied with less than 7V, however, the 5V pin may supply less than five volts and the board may become unstable. If using
more than 12V, the voltage regulator may overheat and damage the board. The recommended
range is 7 to 12 volts. The power pins are as follows:
Vin. The input voltage to the board when it's using an external power source (as opposed
to 5 volts from the USB connection or other regulated power source). You can supply voltage
through this pin, or, if supplying voltage via the power jack, access it through this pin. 5V.This pin outputs a regulated 5V from the regulator on the board. The board can be supplied
with power either from the DC power jack (7 - 12V), the USB connector (5V), or the VIN pin of the
board (7-12V). Supplying voltage via the 5V or 3.3V pins bypasses the regulator, and can damage
your board. We don't advise it. 3V3. A 3.3 volt supply generated by the on-board regulator. Maximum current draw is 50 mA. GND. Ground pins.
IOREF. This pin on the board provides the voltage reference with which the
microcontroller operates. A properly configured shield can read the IOREF pin voltage and select
the appropriate power source or enable voltage translators on the outputs to work with the 5V
or 3.3V. Input and Output
Each of the 14 digital pins on the Uno can be used as an input or output, using pinMode(), digitalWrite(), and digitalRead() functions. They operate at 5 volts. Each receive 20 mA as recommended operating condition and has an internal pull-up resistor
(disconnected by default) of 20-50k ohm. A maximum of 40mA is the value that must not be
exceeded on any I/O pin to avoid permanent damage to the microcontroller.
In addition, some pins have specialized functions:
Serial:0 (RX) and 1 (TX). Used to receive (RX) and transmit (TX) TTL serial data. These pins are
connected to the corresponding pins of the ATmega8U2 USB-to-TTL Serial chip. External Interrupts: 2 and 3. These pins can be configured to trigger an interrupt on a low value, a
rising or falling edge, or a change in value. PWM: 3, 5, 6, 9, 10, and 11. Provide 8-bit PWM output with the analogWrite() function. SPI: 10 (SS), 11 (MOSI), 12 (MISO), 13 (SCK). These pins support SPI communication using the SPI
library. LED: 13. There is a built-in LED driven by digital pin 13. When the pin is HIGH value, the LED is on, when the pin is LOW, it's off. TWI: A4 or SDA pin and A5 or SCL pin. Support TWI communication using the Wire library. The Uno has 6 analog inputs, labeled A0 through A5, each of which provide 10 bits of resolution(i.e. 1024 different values). By default they measure from ground to 5 volts, though is it possible
to change the upper end of their range using the AREF pin and the analogReference() function. There are a couple of other pins on the board:
AREF. Reference voltage for the analog inputs. Used with analogReference(). Reset. Bring this line LOW to reset the microcontroller. Typically used to add a reset button to
shields which block the one on the board.


## Demo video
https://youtu.be/_1aqwbNCXdQ


## Challenge and issues encountered:
The most challenge part is that we made the logo of the campus. We study about how to set each pixel on the LCD screen. It takes our lots of time to put a school badge on the boot screen.
