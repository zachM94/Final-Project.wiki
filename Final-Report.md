--Zachary McQuigg

In 1997 the patent for Bluetooth technology was filed. Since then, this invention has boomed and can now be found in many, if not most, modern electronic devices. These devices range from cellphones, to televisions, to video game systems, and more. Bluetooth technology has given us a way to communicate wirelessly between electronic devices. With the use of Bluetooth technology, a new angle has been opened up for embedded systems.

# WHAT I DID
For this project, I took apart and modified the following remote controlled puppy toy for children:

![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /71PdmmReM9L._SX425_.jpg)

Originally, the device was controlled via an infrared remote controller. This controller had only two functions; tell the puppy to move forward and backward. What I did was rewired the DC motor to be controlled using a Bluetooth transceiver and my phone, rather than the infrared remote. In order to do this, I used an H-Bridge motor driver, a Bluetooth transceiver, and an Arduino Uno microcontroller. On top of this, I also wired a piezo speaker to the microcontroller, so that I could send it commands to play various sounds from my phone. The piezo speaker also allowed me to program a beeping sound when the puppy is moving in reverse. In order to power all these components of the system, I had to use two 9 volt batteries. One battery is used to power the H-Bridge motor driver, while the other powers the Arduino.

By sending text command from my phone to the Blutooth module, I am able to control all these components of the embedded system. In order to send the text commands from my Android phone, I downloaded the "Ardudroid" App. This allows me connect to the Bluetooth modules and send data to it via serial communication.


# COMPONENTS AND COST

[Remote Controlled Puppy](http://www.amazon.com/Kid-Connection-Remote-Controlled-Puppy/dp/B018RH9EH2/ref=sr_1_1?ie=UTF8&qid=1462130531&sr=8-1&keywords=kid+connection+remote+control+puppy) -- $24.95 ($15.00 at Walmart)  
[Arduino Uno](https://www.adafruit.com/products/50) -- $24.95  
[DROK® L298N Motor Drive Controller Board DC Dual H-Bridge](http://www.amazon.com/DROK-Controller-H-Bridge-Mega2560-Duemilanove/dp/B00CAG6GX2?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00) -- $7.99  
[JBtek HC-06 Bluetooth Module](http://www.amazon.com/JBtek-Bluetooth-Converter-Serial-Communication/dp/B00L08GA4Q?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00) -- $7.99  
[Piezo Speaker](https://www.adafruit.com/products/160) -- $1.50  
[2x 9v Batter Clip Connectors](http://www.amazon.com/uxcell-Plastic-Housing-Battery-Connector/dp/B00GN7VIZA/ref=sr_1_10?ie=UTF8&qid=1462130639&sr=8-10&keywords=9+volt+battery+snap+connectors) -- $4.57, 10pcs  
[2x 9V Battery](http://www.amazon.com/Duracell-Alkaline-Battery-Pack-Mn1604/dp/B0039NOKZQ/ref=sr_1_5_a_it?ie=UTF8&qid=1462130762&sr=8-5&keywords=9+volt+battery) -- $6.95  
[Wires](http://www.amazon.com/Yueton-Multicolored-Female-Breadboard-Jumper/dp/B013DSZE8I/ref=sr_1_2?ie=UTF8&qid=1462130860&sr=8-2&keywords=arduino+wires) -- $8.99, 120pcs  

**ALSO REQUIRED:**  
-- Bluetooth Compatible Android Phone  
-- Ardudroid App  

# THE WIRING
The wiring required for this project is rather straight forward. I will start by explaining the H-Bridge motor driver. The motor driver is capable of driving two DC motors. The reseon for using an H-Bridge is to be able to control a DC motor in both directions. This gives the puppy the ability to move forward, as well a backwards. The motor driver that I chose to use is capable of operating at 5V - 35V, however in my case, I am am using 9 volts. On the chip, there is a pin slot labeled 12V. It is here that the positive terminal of the 9V batter clip needs to be plugged into. The negative terminal, of course, needs to be plugged into the slot labeled "GND". It is also important to note that another wire connecting the GND on the Arduino Uno to the GND on the motor driver must also be used. there are two other wires also attached to the Arduino. The first is labeled as "in1" on the H-Bridge, and must go to IO pin 4 on the Arduino, while the second is labeled as "in2" on the H-Bridge, and must go to IO pin 5 on the Arduino. If these wires are plugged into any other pins on the Arduino, then the necessary changes must be made within the code. Wiring the DC motor to the H-Bridge is simple. I plugged the negative terminal on the DC motor into "OUTA1", and the positive terminal into "OUTA2". However, This can be reversed, as long as it is programmed accordingly. 

The wiring of the Bluetooth module is very simple, since there are only four pins and they are all labeled accordingly. The only thing to note here is the Rx (receiver) pin on the Bluetooth module must go to the Tx (transmitter) pin on the Arduino (Pin 1), while the Tx pin on the Bluetooth module needs to go to the Rx pin on the Arduino (pin 0).

All the required wiring can easily be seen by looking at this diagram:

![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /FinalSchem_bb.jpg)

Before:
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /before.jpg)

After:
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /After.jpg)

Complete:
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /Complete.jpg)