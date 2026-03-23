# Lab 7 – There's an App for That
By: Ada Lasley and Allison Lundy

Submitted: 

# Introduction
The purpose of this lab was to continue with the code and circuits created during Lab 6 in order to create an app interface that would control the car from an Android device. By powering the robot with a battery pack, incorporating a Bluetooth module that allows the robot to communicate with an app developed in App Inventor, and using block coding in the app inventor in a way that works with the uploaded Arduino IDE code, we were able to control the robot using an Android device with the app uploaded to it. While we were able to get an app that could control the car when the phone was connected via a cable to the RedBoard, we ran out of time before being able to properly implement the Bluetooth connection in the code. 

# Methods/Tests

<p align="center">
  <img width="380" height="400" alt="image" src= "
https://github.com/user-attachments/assets/bc655118-a729-43c8-881e-c09cfd3979ea"
<br>
  <em>
  <br> Image 1. Initial circuit used to relay Arduino IDE code </em>
</p>

<p align="center">

[schematics and stuff go here]

```c++
//---------------------------------------------------------------------------
// INCLUDE THESE LINES AT THE BEGINNING OF THE SKETCH FILE
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//---------------------------------------------------------------------------
// INCLUDE THIS LINE WITHIN THE SETUP FUNCTION
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

//---------------------------------------------------------------------------
// INCLUDE THESE LINES WITHIN THE LOOP FUNCTION BELOW THE
// "if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard"
// LINE
  recvWithEndMarker();                    // Calls a function to check the software serial port
  if (newData == true)                    // Any new data from the software serial port?
  {
    strcpy(tempChars, receivedChars);    // Creates a copy of the received data
    parseData();                         // Call to a function that parses the received Data
    botDirection = botDir;               // Assigns the direction received via softweare serial port
    motorSpeed = botSpeed;               // Assigns the speed received via softweare serial port
    newData = false;                     // Reset the new data flag
    Serial.println(botDirection);        // Print new direction and speed
    Serial.println(motorSpeed);
  }

//---------------------------------------------------------------------------
// INCLUDE THESE TWO FUNCTIONS AT THE END OF THE SKETCH

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, "\l\n"); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer

}
```

^THIS IS DR JARRO'S CODE THAT WE ADDED, will probably need to cite this

# Results

In order to eventually create an app interface, we had to first fix the broken code that we left Lab 6 with in order to ensure that the car could actually move. Before we began step one, we made sure that we would be able to successfully control the car through the serial monitor. Our functional code is shown below:

```c++
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speedInput;               //the inputted speed by the user
int motor;

float duration, distance; //holds length of sound wave and distance to object

const int trigPin = 6; //trig pin connected to pin 6
const int echoPin = 7; //echo pin connected to pin 7
/********************************************************************************/
void setup()
{

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left fast = fast, med = medium, slow = slow, stop = stop motor");
  Serial.println("Example command: f fast");


  pinMode(trigPin, OUTPUT); //sets trigpin as output
  pinMode(echoPin, INPUT);  //sets echopin as input

}

/********************************************************************************/

void loop()
{

  digitalWrite(trigPin, LOW);   //make sure loop starts with pin LOW
  delayMicroseconds(2);         //make sure pin is LOW for 2 ms
  digitalWrite(trigPin, HIGH);  //set to HIGH to send out sound waves
  delayMicroseconds(10);        //send out sound waves for 10 ms
  digitalWrite(trigPin, LOW);   //turn off sound waves with LOW

  duration = pulseIn(echoPin, HIGH);  //we want to start timing when the echo pin is HIGH
  distance = (duration*.0343)/2;      //calculate distance
  Serial.print("Distance: ");         //print distance label
  Serial.println(distance);           //print distance
  delay(100);                         //wait 
  
  if (distance > 10)  //if the switch is in the ON position
  {
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speedInput = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speedInput);

      motor = decSpeed(speedInput);
 
      Serial.println();

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(motor);                                //drive the right wheel forward
        leftMotor(motor);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-motor);                               //drive the right wheel forward
        leftMotor(-motor);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-motor);                               //drive the right wheel forward
        leftMotor(motor);                                 //drive the left wheel forward
       
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(motor);                                //drive the right wheel forward
        leftMotor(-motor);                                //drive the left wheel forward
        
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

/*******************************************************************************/
int decSpeed(String speedInput)
{
  int newMotor;

if (speedInput == "fast")
      {
        newMotor = 250;
      }
       else if (speedInput == "med")
      {
        newMotor = 175;
      }
       else if (speedInput == "slow")
      {
        newMotor = 110;
      }
       else if (speedInput == "stop")
      {
        newMotor = 0;
      }
      return newMotor;
}
```
Using this code, we were able to move on to developing the app. 

[PUT IN IMAGES FOR BLOCK CODES...?]

After showing that the app works to control the car, we next tried to integrate a Bluetooth module to wirelessly control the circuit. First, we wired the module into the circuit. 

[PUT IN IMAGE OF BLUETOOTH THING IN CIRCUIT]

Next, we integrated the code segments for the Bluetooth module into our code. After inserting the segments, our code looked like this:

```c++

// INCLUDE THESE LINES AT THE BEGINNING OF THE SKETCH FILE
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars]; 

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
int motorSpeed = 0;
boolean newData = false;



//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speedInput;               //the inputted speed by the user
int motor;

float duration, distance; //holds length of sound wave and distance to object

const int trigPin = 6; //trig pin connected to pin 6
const int echoPin = 7; //echo pin connected to pin 7
/********************************************************************************/
void setup()
{
  // INCLUDE THIS LINE WITHIN THE SETUP FUNCTION
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left fast = fast, med = medium, slow = slow, stop = stop motor");
  Serial.println("Example command: f fast");


  pinMode(trigPin, OUTPUT); //sets trigpin as output
  pinMode(echoPin, INPUT);  //sets echopin as input

}

/********************************************************************************/

void loop()
{

  digitalWrite(trigPin, LOW);   //make sure loop starts with pin LOW
  delayMicroseconds(2);         //make sure pin is LOW for 2 ms
  digitalWrite(trigPin, HIGH);  //set to HIGH to send out sound waves
  delayMicroseconds(10);        //send out sound waves for 10 ms
  digitalWrite(trigPin, LOW);   //turn off sound waves with LOW

  duration = pulseIn(echoPin, HIGH);  //we want to start timing when the echo pin is HIGH
  distance = (duration*.0343)/2;      //calculate distance
  Serial.print("Distance: ");         //print distance label
  Serial.println(distance);           //print distance
  delay(100);                         //wait 
  
  if (distance > 10)  //if the switch is in the ON position
  {
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speedInput = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speedInput);

      motor = decSpeed(speedInput);
 
      Serial.println();
    }
      // INCLUDE THESE LINES WITHIN THE LOOP FUNCTION BELOW THE
      // "if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard"
      // LINE
      recvWithEndMarker();                    // Calls a function to check the software serial port
      if (newData == true)                    // Any new data from the software serial port?
      {
    strcpy(tempChars, receivedChars);    // Creates a copy of the received data
    parseData();                         // Call to a function that parses the received Data
    botDirection = botDir;               // Assigns the direction received via softweare serial port
    motorSpeed = botSpeed;               // Assigns the speed received via softweare serial port
    newData = false;                     // Reset the new data flag
    Serial.println(botDirection);        // Print new direction and speed
    Serial.println(motorSpeed);
    }

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(motor);                                //drive the right wheel forward
        leftMotor(motor);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-motor);                               //drive the right wheel forward
        leftMotor(-motor);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-motor);                               //drive the right wheel forward
        leftMotor(motor);                                 //drive the left wheel forward
       
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(motor);                                //drive the right wheel forward
        leftMotor(-motor);                                //drive the left wheel forward
        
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

/*******************************************************************************/
int decSpeed(String speedInput)
{
  int newMotor;

if (speedInput == "fast")
      {
        newMotor = 250;

      }
       else if (speedInput == "med")
      {
        newMotor = 175;

      }
       else if (speedInput == "slow")
      {
        newMotor = 110;

      }
       else if (speedInput == "stop")
      {
        newMotor = 0;

      }
      return newMotor;
}
// INCLUDE THESE TWO FUNCTIONS AT THE END OF THE SKETCH

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, "\l\n"); // this continues where the previous call left off
    strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    //botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer

}
```
Next, we began to integrate the Bluetooth module into our block coding.

[INSERT FINAL BLOCK CODING]

However, we ran out of time before we were able to get the wireless controller working. [INSERT MORE DETAILS HERE]



# Discussion



# Conclusion

