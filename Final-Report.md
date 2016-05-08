--Zachary McQuigg

1: [WHY USE BLUETOOTH?](https://github.com/zachM94/Final-Project/wiki/Final-Report#why-use-bluetooth)  
2: [WHAT I DID](https://github.com/zachM94/Final-Project/wiki/Final-Report#what-i-did)  
3: [COMPONENTS AND COST](https://github.com/zachM94/Final-Project/wiki/Final-Report#components-and-cost)  
4: [THE WIRING](https://github.com/zachM94/Final-Project/wiki/Final-Report#the-wiring)  
5: [RESULTS](https://github.com/zachM94/Final-Project/wiki/Final-Report#results)  
6: [THE CODE](https://github.com/zachM94/Final-Project/wiki/Final-Report#the-code)  
7: [CONCLUSION](https://github.com/zachM94/Final-Project/wiki/Final-Report#conclusion)  
8: [REFERENCES](https://github.com/zachM94/Final-Project/wiki/Final-Report#references)  

# WHY USE BLUETOOTH?

In 1997 the patent for Bluetooth technology was filed. Since then, this invention has boomed and can now be found in many, if not most, modern electronic devices. These devices range from cellphones, to televisions, to video game systems, and more. Bluetooth technology has given us a way to communicate wirelessly between electronic devices. With the use of Bluetooth technology, a new angle has been opened for embedded systems.

# WHAT I DID
For this project, I took apart and modified the following remote controlled puppy toy for children:

![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project /71PdmmReM9L._SX425_.jpg)

Originally, the device was controlled via an infrared remote controller. This controller had only two functions; tell the puppy to move forward and tell the puppy to move backward and turn. What I did was rewired the DC motor to be controlled using a Bluetooth transceiver and my phone, rather than the infrared remote. In order to do this, I used an H-Bridge motor driver, a Bluetooth transceiver, and an Arduino Uno microcontroller. On top of this, I also rewired the speaker within the puppy to my microcontroller, so that I could send it commands and control the sound outputted. The speaker also allowed me to program a beeping sound when the puppy is moving in reverse. Along with the speaker, I also routed an LED to the nose of the puppy, so that I could have the puppies nose light up in different ways based on the command I sent it. In order to power all these components of the system, I had to use two 9 volt batteries. One battery is used to power the H-Bridge motor driver, while the other powers the Arduino.

By sending text commands from my phone to the Bluetooth module, I am able to control all these components of the embedded system. In order to send the text commands from my Android phone, I downloaded the "Ardudroid" App. A picture of this can be seen here:

![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/ardudroid.png)

 What this does is allow me connect to the Bluetooth module and send data to it via serial communication.


# COMPONENTS AND COST

[Remote Controlled Puppy](http://www.amazon.com/Kid-Connection-Remote-Controlled-Puppy/dp/B018RH9EH2/ref=sr_1_1?ie=UTF8&qid=1462130531&sr=8-1&keywords=kid+connection+remote+control+puppy) -- $24.95 ($15.00 at Walmart)  
[Arduino Uno](https://www.adafruit.com/products/50) -- $24.95  
[DROK® L298N Motor Drive Controller Board DC Dual H-Bridge](http://www.amazon.com/DROK-Controller-H-Bridge-Mega2560-Duemilanove/dp/B00CAG6GX2?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00) -- $7.99  
[JBtek HC-06 Bluetooth Module](http://www.amazon.com/JBtek-Bluetooth-Converter-Serial-Communication/dp/B00L08GA4Q?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00) -- $7.99  
[2x 9v Batter Clip Connectors](http://www.amazon.com/uxcell-Plastic-Housing-Battery-Connector/dp/B00GN7VIZA/ref=sr_1_10?ie=UTF8&qid=1462130639&sr=8-10&keywords=9+volt+battery+snap+connectors) -- $4.57, 10pcs  
[2x 9V Battery](http://www.amazon.com/Duracell-Alkaline-Battery-Pack-Mn1604/dp/B0039NOKZQ/ref=sr_1_5_a_it?ie=UTF8&qid=1462130762&sr=8-5&keywords=9+volt+battery) -- $6.95  
[Blue LED](https://www.superbrightleds.com/moreinfo/component-leds/5mm-blue-led-30-degree-viewing-angle-4600-mcd/267/1194/?utm_source=googlebase&utm_medium=base&utm_content=RL5-B4630&utm_campaign=GoogleBaseChild&gclid=Cj0KEQjwx7u5BRC1lePz2biJpIYBEiQA-ZeDmrGkVhf1kOAuqBxFh-FIDMb0g0-TYVUNZNBu46B4i90aAn-c8P8HAQ) -- $0.72  
[Wires](http://www.amazon.com/Yueton-Multicolored-Female-Breadboard-Jumper/dp/B013DSZE8I/ref=sr_1_2?ie=UTF8&qid=1462130860&sr=8-2&keywords=arduino+wires) -- $8.99, 120pcs  

Total Cost: ~$77.16  

**ALSO REQUIRED:**  
-- Bluetooth Compatible Android Phone  
-- Ardudroid App Found on Google Play

# THE WIRING
The wiring required for this project is rather straight forward. I will start by explaining the H-Bridge motor driver. The motor driver is capable of driving two DC motors. The reason for using an H-Bridge is to be able to control a DC motor in both directions. This gives the puppy the ability to move forward, as well a backwards. The motor driver that I chose to use is capable of operating at 5V - 35V, however in my case, I am using 9 volts. On the chip, there is a pin slot labeled 12V. It is here that the positive terminal of the 9V battery clip needs to be plugged into. The negative terminal, of course, needs to be plugged into the slot labeled "GND". It is also important to note that another wire connecting the GND on the Arduino Uno to the GND on the motor driver must also be used. there are two other wires also attached to the Arduino. The first is labeled as "in1" on the H-Bridge, and must go to IO pin 4 on the Arduino, while the second is labeled as "in2" on the H-Bridge, and must go to IO pin 5 on the Arduino. If these wires are plugged into any other pins on the Arduino, then the necessary changes must be made within the code. Wiring the DC motor to the H-Bridge is simple. I plugged the negative terminal on the DC motor into "OUTA1", and the positive terminal into "OUTA2". However, This can be reversed, as long as it is programmed accordingly. 

The wiring of the Bluetooth module is very simple, since there are only four pins and they are all labeled accordingly. The only thing to note here is the Rx (receiver) pin on the Bluetooth module must go to the Tx (transmitter) pin on the Arduino (Pin 1), while the Tx pin on the Bluetooth module needs to go to the Rx pin on the Arduino (pin 0).

Along with the H-Bridge and the Bluetooth module, I wired an LED into the puppy, and also rewired the puppy's speaker to connect it to my Arduino. The LED was a straight forward process of routing wires from the Arduino to the LED I placed within the nose of the puppy. The speaker, however took a little more work. What I had to do here was unsolder the wires from the puppies main circuit board, and in turn connect them to the Arduino, using pins, 6 and GND.

All the required wiring can easily be seen by looking at this diagram:

![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/FinalSchem_bb1.jpg)


**I'm am now going to present several pictures that were taken throughout the completion of this project:

**Original Wiring Before Any Modification:**
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/before1.jpg)

**View of H-Bridge Motor Driver After Being Wired up:**
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/After1.jpg)

**Close Up of The Head After Adding The LED:**
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/Head.jpg)

**The Completed Wiring of the Puppy:**
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/Complete2.jpg)

**The Finished Product Once Put Back Together:**
![](https://raw.githubusercontent.com/wiki/zachM94/Final-Project/Finished Puppy.jpg)

# RESULTS
After completing this project, I was very pleased with the resulting outcome. Everything that I wanted the puppy toy to do was accomplished. When working on this project, one of the biggest roadblocks I hit was making the speaker beep as the toy went in reverse. The problem I had initially was I could not use a delay within my code to turn the beeping sound on and off. I had to find a solution to this problem that worked without using delay. In the code section I explain how I solved this problem. For the most part though, the programming and wiring of this device went rather smoothly. The main functions that it has are as follows:

1:  
 -Move Forward
 -Play an initial tone sequence when forward command is sent.  
 -Turn on the LED within the nose when the forward command is sent.

2:  
-Move Backward  
-While moving backwards play a beeping tone and blink the LED.  

3:  
-Stop the puppy from moving.   

4:  
-Have the puppy play a musical note sequence when a specific command is sent.  

All these function can be seen working properly in my video demo.

# THE CODE
While there were some struggles throughout the programming of this device, I was able to solve all the problems I had. In order to better explain the code I will show specific snippets and explain them.

**The Commands:**



    switch (command) {
    case 'q': //Go forward
      digitalWrite(in1, LOW);
      digitalWrite(in2, HIGH);
      for (int thisNote = 0; thisNote < 7; thisNote++) {
        int noteDuration = 1000 / noteDurationFwT[thisNote];
        tone(6, hobbit[thisNote], noteDuration);
        int pauseBetweenNotes = noteDuration * 1.30;
        digitalWrite(7, HIGH);
        delay(pauseBetweenNotes);
        digitalWrite(7, LOW);
      }
      beep = 0;
      break;
    
    case 'w': //Go in reverse
      digitalWrite(in1, HIGH);
      digitalWrite(in2, LOW);
      beep = 1;
      break;

    case 'e': //Stop motor
      digitalWrite(in1, LOW);
      digitalWrite(in2, LOW);
      beep = 0;
      break;
  
    case 'h': //play beginning of concerning hobbits
      for (int thisNote = 0; thisNote < 20; thisNote++) {
        int noteDuration = 1000 / noteDurationHob[thisNote];
        tone(6, hobbit[thisNote], noteDuration);
        
        int pauseBetweenNotes = noteDuration * 1.30;
        delay(pauseBetweenNotes);
      }
      beep = 0;
      break;  
    }

In order to program the Bluetooth module to receive commands and direct the Arduino to control the various components, I used a switch case statement. The commands that this statement accepts are 'q' (forward), 'w' (backward), 'e' (stop), and 'h' (play tune). These are just the commands I programmed, but any letter can be used. Each one of these commands are transmitted from the Ardudroid app and received with the Bluetooth transceiver via serial communication. 

Under command 'q' it can be seen that 'in1' is set to low and 'in2' is set to high. Each one of these outputs represent the in1 and in2 pins on the H-Bridge motor driver. Therefore, by setting one to low and the other to high, I am able to make the puppy move forward. Also programmed into this command is the nose LED turning on and the speaker playing a note sequence. 

For command 'w', I reversed which pins on the motor driver were high, and which were low. By doing this, I was able to make my puppy go in reverse instead. Along with this, I made the puppy beep and blink the LED within his nose. These two actions required me to find a solution without the use of the "delay()" function. The reason for not using delay() is because that function pauses the program for the time specified. Therefore, while the puppy was in between beeps, I was unable to send it a new command, which caused a lot of issues. I explain how I fixed this issue further down in the report.

For command 'e', I simply set each pin on the motor driver to low, which in turn stops the DC motor.

For command 'h', I set up a small musical tone sequence to be outputted on the speaker. The actual tone I am playing there is the beginning part of _Concering Hobbits_ from the _Lord of The Rings_, but it is kind of hard to tell since I was only able to play one note at a time. The reason I programmed the note sequence was to give the speaker some more functionality. How I programmed this was pretty simple. I had an array of notes and another array of note duration. By setting up a for loop that looped once for every note, I was able to output these notes to the speaker using the tone() function. This same technique was also used for the tone sequence under command 'q'.

**No delay beep cycle:**
 
    unsigned long currentTime = millis();
    if (currentTime - previousTime >= interval) {
      previousTime = currentTime;

      if (check == 0) {
        check = 1;
      } 
      else {
        check = 0;
      }  
    }
    if (beep == 1){
      if (check == 1) {
        digitalWrite(7, HIGH);
        tone(6, NOTE_B3);
      } 
      else {
        noTone(6);
        digitalWrite(7, LOW);
      }
    }
    else{
      noTone(6);
      digitalWrite(7, LOW);
    }

In order to not use a delay when beeping and blinking the LED while the puppy moves in reverse, I had to use the function, millis(). What this function does is counts the time in millisecond that the Arduino has been running the current program. By setting a 'currentTime' variable equal to this function and updating a 'previousTime' function with 'currentTime', I was able to devise the algorithm I needed to rid the 'w' command from using delay. Each time the currentTime - previousTime is greater that or equal to an interval that I set to 500 milliseconds earlier in the program, a 'check' variable is either set to 1 or 0. When this is set to 1, the beep and blink will output, but there is one more thing I had to take into consideration. I had to find a way to stop this sequence from happening when a new command was transmitted, to I created a 'beep' variable. In every command except for 'w', I set 'beep' to 0. In 'w', I set this variable to 1, which I used, along with 'check', to begin the beep cycle.

# CONCLUSION

This project was a great success. I had fun doing it and am very pleased with the results that I got. Every function that I wanted the puppy to have was implemented and is working correctly. It felt great to have this project come out as a success and has allowed me to appreciate embedded systems that much more.

# REFERENCES


"ArduDroid: A Simple 2-Way Bluetooth-based Android Controller for Arduino." Techbitar.com. 30 Oct. 2013. Web. 16 Apr. 2016.

"ARDUINO BLUETOOTH BASICS." Tinkernut.com. Web. 16 Apr. 2016.

"Blink Without Delay." Arduino.cc. 28 July 2015. Web. 1 May 2016.

"BLUETOOTH-SERIAL-HC-06." Olimex.com. Guangzhou HC Information Technology Co. Web. 14 Apr. 2016. <[https://www.olimex.com/Products/Components/RF/BLUETOOTH-SERIAL-HC-06/resources/hc06.pdf](https://www.olimex.com/Products/Components/RF/BLUETOOTH-SERIAL-HC-06/resources/hc06.pdf)>.

"DUAL FULL-BRIDGE DRIVER." Tech.dmu.ac.uk. STMicroelectronics, Jan. 2000. Web. 14 Apr. 2016. <[http://www.tech.dmu.ac.uk/~mgongora/Resources/L298N.pdf](http://www.tech.dmu.ac.uk/~mgongora/Resources/L298N.pdf)>.

