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


# Test Procedures

**Part 1 – Assemble and test your robot**

1. Assemble your robot by attaching the wheels to the motors used in Lab 6. Attach the wheel/motor assembly to the chassis being careful with the alignment. 

![image](https://github.com/user-attachments/assets/7720ea6b-7b1e-45da-ad7a-019091144b30)

> Picture 2: Fully assembled motor car using SparkFun Inventor’s Kit. 

2. Verify that the robot moves forward, backward, right, and left according to the commands sent via serial communications. 

3. Locate the battery pack on the bottom of the robot such that it will not touch the floor when the binder clip is installed. 

  

**Part 2 – Develop the App**

1. Create an account and log in to the App Inventor 2 Web-based tool. 

![image](https://github.com/user-attachments/assets/c64c9477-913e-4aa6-8989-e76375276350)

> Picture 3: Account created using app inventor website and starting to build the app.

2. Create a new project and give it a descriptive name, use the team members’ names so that the name is different from any other app in the lab. 

3. In the Designer environment, insert one button to initialize the serial communications, one label to display any communication string received from the Arduino, and as many user interface objects as you need to move the car: forward, backwards, left, and right. 

4. From the Connectivity section add a Serial component and from the Sensors section add a Clock component.  

5. Switch to the Blocks environment and add the blocks shown in Figure 4 to establish the communications after pressing the serial communications button. 

![image](https://github.com/user-attachments/assets/2a3ddb97-c778-4c8f-86df-2d30a4e34c0a)

> Picture 4: Example of some blocks that were added to our app. 

6. Use the block “call serialObject.WriteSerial.data” and a regular “text” block to send the commands to the RedBoard.  

7. Build your app (Build>Android App (.apk)) and use the QR code to install it on your phone to test it using a USB-C to USB-A adapter and the regular Arduino cable to connect your phone to the RedBoard. Connect the battery pack and test your remote control. 
 

# Results

**Part 1: Assemble and test your robot** 

We used the code from a prior lab, lab 6, and made sure the car moved. The code will is inserted below:



```cpp
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 7;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 6;            //control pin 2 on the motor driver for the right motor
const int PWMA = 5;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate



String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction
String speedLevel;
int motorspeed;

const int trigPin = 12;
const int echoPin = 11;

float distanceRead, duration;
/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  duration = pulseIn(echoPin, HIGH);
  distanceRead = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distanceRead);
  


 
  
  if (distanceRead > 10)//digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      speedLevel = Serial.readStringUntil(' ');

      if (speedLevel == "slow") motorspeed=50;
      if (speedLevel == "medium") motorspeed=150;
      if (speedLevel == "fast") motorspeed=255;

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(-motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                 //drive the left wheel forward
                  
    
       
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "stop")
      {
        rightMotor(0);
        leftMotor(0);
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed



  
}

```
> Figure 1: Code from Arduino IDE to make the car move 


**Part 2: Develop the App** 

The App we created to work with the car through the App Inventor website is shown below, along with what we had in the blocks section. The blocks section is the "code" that assigns the function to each of the buttons, in turn making the car move depending on what speed and direction you choose.

![App on Phone Lab 8](https://github.com/user-attachments/assets/64852c4e-6dcf-45fa-8464-6f1756d2e304)
> Picture 4: The App we developed to move the car based on speed and direction

![Screenshot 2025-03-26 213909](https://github.com/user-attachments/assets/43db3e6d-d067-4b00-8b5d-6023839704fa)
> Picture 5: This is the blocks


**Part 3: Wireless Remote** 

We did not make it to this part of the lab.

### Discussion of Results

Part 1: The code we have provided was what we used in lab 6 to get our car to move when entering either f, b, l, r, for direction, and 50, 150, or 255 for speed. This helped us make sure our car was working and able to do these movements with something we had done in the previous lab.

Part 2: We did not finish part two,  but we completed all of the steps up to the app completely working with the car. We created the app in the App Inventor 2 Web-based tool, adding the initializer, label, and two "ListPicker" buttons to be able to choose what speed you wanted and what direction you wanted to set the car to. The blocks are what make up the code, and this is the part that we could not get completely correct to finalize and publish our app.

Part 3: We did not make it to this part of the lab.

# Discussion

### Part 1 Discussion Question: 

In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?

The minimum speed to move the complete car is 33. We tested this by starting at 50, the slowest speed we had as an option for moving the car, then used trial and error, decreasing the speed we entered. For any number below 33 for speed, the car did not move, so the minimum is 33.


# Conclusion

Lab 8 challenged both Emily and I, but we learned a lot about app development and the ability to use blocks to create the communication between the app and the car. While we were able to build the car and ensure it was working properly from our code used in Lab 6, we encountered challenges in fully integrating the app and the robot, using the app to control the car. We continued to change and try different approaches within the blocks section, and debug through testing, but we ran out of time. Although we did not finish step 2 and get to step 3, enabling the Bluetooth wireless remote, we gained a foundation in using MIT App Inventor, which may be useful for future labs or senior design. After reflecting on this lab, we will refine our approach in future labs to troubleshoot and use critical thinking to get closer to our end goal.