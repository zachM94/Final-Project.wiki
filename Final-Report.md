--Zachary McQuigg

In 1997 the patent for Bluetooth technology was filed. Since then, this invention has boomed and can now be found in many, if not most, modern electronic devices. These devices range from cellphones, to televisions, to video game systems, and more. Bluetooth technology has given us a way to communicate wirelessly between electronic devices. With the use of Bluetooth technology, a new angle has been opened up for embedded systems.

# WHAT I DID
For this project, I took apart and modified the following remote controlled puppy toy for children:

![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /71PdmmReM9L._SX425_.jpg)

Originally, the device was controlled via an infrared remote controller. This controller had only two functions; tell the puppy to move forward and backward. What I did was rewired the DC motor to be controlled using a Bluetooth transceiver and my phone, rather than the infrared remote. In order to do this, I used an H-Bridge motor driver, a Bluetooth transceiver, and an Arduino Uno microcontroller. On top of this, I also wired a piezo speaker to the microcontroller, so that I could send it commands to play various sounds from my phone. The piezo speaker also allowed me to program a beeping sound for when the puppy is moving in reverse. By sending text command from my phone to the. 

In order to power all these components, I had to use two 9 volt batteries. One battery is used to power the H-Bridge motor driver, while the other powers the Arduino.