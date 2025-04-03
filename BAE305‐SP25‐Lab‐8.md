# Laboratory Report for Lab 8 of BAE305 Spring 2024 

# Lab 8- There’s an App for That: App Development

*By: Chloe Osborne and Emily Mallory*

**Submitted 4/02/2025** 

# Introduction/Summary
The objective of this lab is to develop a mobile app that can remotely control the SparkFun Robot car using serial and Bluetooth communication. Through this lab, we will explore the basics of mobile app development using MIT App Inventor, which is a web-based development tool designed for Android applications. By using Bluetooth communication, we aim to replace traditional USB connections to a computer with a wireless interface, enhancing the robot’s mobility and usability. 

This lab builds on work from previous labs by using the assembled SparkFun Robot, which allows us to control its movement using commands sent from a mobile device. The lab is divided into three main parts: assembling and testing the robot, developing a basic remote-control app, and implementing Bluetooth functions for wireless control. Unfortunately, we ran out of time by the end of the lab and did not get to part 3, which includes Bluetooth functions.

# Materials/Testing Equipment 

• A Computer running Arduino IDE, and Chrome Browser. 

• A smartphone running an Android OS with the MIT AI2 Companion app installed.

• SparkFun Inventor’s kit 

* RedBoard 

* Ultrasonic sensor 

* Two motors 

* Motor Driver 

* Battery pack 

• A cable/adaptor to connect the smartphone to the RedBoard. 

• An HC-05 Bluetooth UART Module 

![image](https://github.com/user-attachments/assets/63e056bf-2ae1-460f-bbff-4db061ddb43e)

> Picture 1; Spark's Kit


# Test Procedures Emily:)

** Part 1 – Assemble and test your robot **

1. Assemble your robot by attaching the wheels to the motors used in Lab 6. Attach the wheel/motor assembly to the chassis being careful with the alignment. 

Figure __: Fully assembled motor car using SparkFun Inventor’s Kit. 

2. Verify that the robot moves forward, backward, right, and left according to the commands sent via serial communications. 

3. Locate the battery pack on the bottom of the robot such that it will not touch the floor when the binder clip is installed. 

  

** Part 2 – Develop the App **

1. Create an account and log in to the App Inventor 2 Web-based tool. 

Figure __: 

2. Create a new project and give it a descriptive name, use the team members’ names so that the name is different from any other app in the lab. 

Figure __: 

3. In the Designer environment, insert one button to initialize the serial communications, one label to display any communication string received from the Arduino, and as many user interface objects as you need to move the car: forward, backwards, left, and right. 

4. From the Connectivity section add a Serial component and from the Sensors section add a Clock component.  

5. Switch to the Blocks environment and add the blocks shown in Figure __ to establish the communications after pressing the serial communications button.  

Figure __ shows an example of this code. 

6. Use the block “call serialObject.WriteSerial.data” and a regular “text” block to send the commands to the RedBoard.  

Figure __: 

7. Build your app (Build>Android App (.apk)) and use the QR code to install it on your phone to test it using a USB-C to USB-A adapter and the regular Arduino cable to connect your phone to the RedBoard. Connect the battery pack and test your remote control. 
 

# Results Chloe:)

**Part 1: Assemble and test your robot** 

We used the code from a prior lab, lab 6, and made sure the car moved. The code will is inserted below:


**Part 2: Develop the App** 

![App on Phone Lab 8](https://github.com/user-attachments/assets/64852c4e-6dcf-45fa-8464-6f1756d2e304)
> Picture 2; The App we developed to move the car based on speed and direction

![Screenshot 2025-03-26 213909](https://github.com/user-attachments/assets/43db3e6d-d067-4b00-8b5d-6023839704fa)
> Picture 3; This is the blocks

**Part 3: Wireless Remote** 
We did not make it to this part of the lab.

### Discussion of Results Chloe :)

Part 1: The code we have provided was what we used in lab 6 to get our car to move when entering either f, b, l, r, for direction, and 50, 150, or 255 for speed. This helped us make sure our car was working and able to do these movements with something we had done the previous lab.

Part 2: We did not finish part two,  but we completed all of the steps up to the app completely working with the car. We created the app in the App Inventor 2 Web-based tool, adding the initializer, label, and two "ListPicker" buttons to be able to choose what speed you wanted and what direction you wanted to set the car to. The blocks are what makes up the code 

Part 3: We did not make it to this part of the lab.

# Discussion

### Part 1 Discussion Question: In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?

The minimum speed to move the complete car is 33. We tested this by starting at 50, the slowest speed we had as an option for moving the car, then used trial and error, decreasing the speed we entered. For any number below 33 for speed, the car did not move, so the minimum is 33.


# Conclusion
Lab 8 challenged both Emily and I, but we did both learn a lot about app development and navigating the __ website. 