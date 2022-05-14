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

* Humidity sensor * 1
<img width="260" alt="image" src="https://user-images.githubusercontent.com/98713408/168407882-4f30deaa-26b0-4821-a7fe-6045ac575935.png">


* Jumper wires
<img width="254" alt="image" src="https://user-images.githubusercontent.com/98713408/168375476-c4c60e10-4b8b-4824-8db7-1b7f39b84284.png">


* LCD * 1
<img width="208" alt="image" src="https://user-images.githubusercontent.com/98713408/168375544-8ed4781b-cfd8-4686-991b-8cf58eb62ef8.png">
<img width="460" alt="image" src="https://user-images.githubusercontent.com/98713408/168407927-b8cd8dc0-0f7e-44fc-a49b-074924601e5f.png">


## Component set up


## Circuit
Here is the breadboard layout. 
![AdeeptWeatherBox-](https://user-images.githubusercontent.com/98713408/168407719-88848d9e-ae5b-4479-9182-3ac25ea01a76.jpg)


## Demo video
https://www.youtube.com/watch?v=fGmVxUpVd8U


## Challenge and issues encountered:
The most confuse part is that I cannot generate the random number successfully during the game process. When I write a loop code to keep generate the random number during the game, it also will make a zero for the variable. Another issue I meet during the project is the accuracy of the ultrasonic distance sensor. We need a more advance arithmetic of distance to improve the game quality.
