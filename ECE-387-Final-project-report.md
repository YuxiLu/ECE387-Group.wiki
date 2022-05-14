# Final group Project report
By Rui Yang, Zhilong Yu, Yuxi Lu, Mingshuai Song
## project description
Our team assembled a device that can detect the presence of temperature and humidity, air pressure, air pollution, smoke, flammable gases and light. And use LCD to display data, in addition we installed buzzer, LED and four buttons. The first and second blue buttons change what we measure, and you can choose a different number of pages to measure the index you want. The third red button means power on, and the fourth white button means power off. Through the video, we can clearly observe that when we change the surrounding environment, the data of the LCD is also changing, accompanied by the flashing of the LED lights and the sound of the buzzer. This device can help us play a big role in our lives. We can judge the quality of the surrounding air through LCD data, and even we can use it to judge whether there are dangerous gases in the air, such as combustible gases. In addition, we can also use this device to judge whether the index in the air meets certain specific standards. And I think this device can also help us prevent air pollution in time, when the air pollution index is greater than a certain value, this device will remind people the recent conditions.


## Components Required:

* Arduino R3 board * 1
<img width="242" alt="image" src="https://user-images.githubusercontent.com/98713408/168375360-67dcc08b-d7b6-4c2c-90bc-1ab6119f0f8b.png">

* Breadboard * 2
<img width="334" alt="image" src="https://user-images.githubusercontent.com/98713408/168375382-89baba8e-bf8a-42bf-aad5-6975684b09d1.png">

* Passive buzzer * 1
<img width="161" alt="image" src="https://user-images.githubusercontent.com/98713408/168375410-1284e928-21be-4af3-a1ae-2cb84ff74011.png">

* 330-ohm resistor * 3
<img width="143" alt="image" src="https://user-images.githubusercontent.com/98713408/168375435-437c9cf2-3712-410e-9078-7d385cf707b3.png">

* 10k Potentiometer * 4
<img width="97" alt="image" src="https://user-images.githubusercontent.com/98713408/168375133-b6ef0ed3-5f6c-44d0-8605-8b5900782720.png">

* Ultrasonic sensor * 1
<img width="338" alt="image" src="https://user-images.githubusercontent.com/98713408/168375942-3d49f6b3-e565-4db6-abe6-74d1ce8e996e.png">

* Jumper wires
<img width="254" alt="image" src="https://user-images.githubusercontent.com/98713408/168375476-c4c60e10-4b8b-4824-8db7-1b7f39b84284.png">

* LED * 3
<img width="316" alt="image" src="https://user-images.githubusercontent.com/98713408/168375825-a86e2b2c-5557-4f5b-bb22-13cc2d11094f.png">

* LCD * 1
<img width="208" alt="image" src="https://user-images.githubusercontent.com/98713408/168375544-8ed4781b-cfd8-4686-991b-8cf58eb62ef8.png">

## Component set up
The potentiometer's signal part is connected with the analog pin of the Arduino board. By spin the screw on the potentiometer, Arduino will get the different analog value, so that how the position of lock can be detected. The Arduino board will check the state of the game continuously to make sure the LCD always display the right game process.
I use the ultrasonic sensor to detect the player. During the process, the ultrasonic sensor emits a sonic wave to the front, when the sonic wave touches an object, it will be reflected back to the sensor and be received by the sensor. By calculating the time of emitting and reflecting, the ultrasonic sensor can detect the distance of the object. When there is no object in front of the sensor, the ultrasonic sensor will get a very large value which means the path is safe. When the ultrasonic sensor shows the value is keeping decreasing, that indicates the encounter with the object, and it is approaching the sensor. When Sensor finds that the object is too close, the buzzer will be activated by the board and make the alarm.
# Details of ultrasonic sensor code:
<img width="504" alt="image" src="https://user-images.githubusercontent.com/98713408/168391439-55c59629-3ee7-4388-a008-ee754f1e41b6.png">


## Circuit
Here is the breadboard layout. 
<img width="843" alt="image" src="https://user-images.githubusercontent.com/98713408/168389406-4af3bc26-f213-4d21-a0d9-e70863b5b3da.png">

## Demo video
https://www.youtube.com/watch?v=fGmVxUpVd8U


## Challenge and issues encountered:
The most confuse part is that I cannot generate the random number successfully during the game process. When I write a loop code to keep generate the random number during the game, it also will make a zero for the variable. Another issue I meet during the project is the accuracy of the ultrasonic distance sensor. We need a more advance arithmetic of distance to improve the game quality.
