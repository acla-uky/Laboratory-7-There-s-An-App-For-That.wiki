# Lab 7 – There's an App for That
By: Ada Lasley and Allison Lundy

Submitted: 

# Introduction
The purpose of this lab was to continue with the code and circuits created during Lab 6 in order to create an app interface that would control the car from an Android device. By powering the robot with a battery pack, incorporating a Bluetooth module that allows the robot to communicate with an app developed in App Inventor, and using block coding in the app inventor in a way that works with the uploaded Arduino IDE code, we were able to control the robot using an Android device with the app uploaded to it. While we were able to get an app that could control the car when the phone was connected via a cable to the RedBoard, we ran out of time before being able to properly implement the Bluetooth connection in the code. 

# Methods/Tests
The car was assembled by attaching wheels to the DC motors previously used in Lab 6. The motor and wheel assemblies were then mounted onto the back of the circuit boards well as a battery pack. The assembled robot was connected to a computer via USB, and serial communication was established using the Arduino IDE Serial Monitor. Commands were transmitted to the robot to verify directional movement, including forward, backward, left, and right motion. Motor performance was evaluated to determine the minimum input speed required to move the fully assembled robot.

The MIT App Inventor 2 website was used to enable remote control of the robot via serial communication. Within the Designer interface, a user interface was constructed consisting of a button to initialize communication, a label to display incoming data, and multiple control buttons to operate the robot in forward, backward, left, and right directions at a minimum of three different speeds. Our chosen way of setup for this description can be seen in the results section. 

A Serial connectivity component and a Clock component were added to the application. In the Blocks environment, logic was implemented to establish communication upon pressing the initialization button and to periodically read incoming serial data. The communication structure followed the format shown in Figure 1 which was provided in the lab manual. 

<p align="center">
<img width="542" height="470" alt="Screenshot 2026-03-23 at 2 16 52 PM" src="https://github.com/user-attachments/assets/262e5a75-9af2-4af5-ae1f-48fad15955cf" />
<br>
  <em>
  <br> Image 1. Format for blocking of first app </em>
</p>


Each control button was programmed to send specific text-based commands to the microcontroller using serial communication, replicating functionality previously achieved with the Arduino Serial Monitor. 

The app was compiled into an .apk and installed on a mobile device (Dr. Jarro’s) via QR code, and the phone was manually connected to the robot using a cable. The robot was powered using the onboard battery pack, and functionality of the remote-control interface was tested.
To enable wireless control, a Bluetooth module was integrated into the robot’s circuitry on a breadboard. The module was wired according to the configuration shown in Figure 2 as provided in the lab manual. 

<p align="center">
<img width="449" height="282" alt="Screenshot 2026-03-23 at 2 23 48 PM" src="https://github.com/user-attachments/assets/4885d791-5501-498b-8281-c53d1a0c6173" />
<br>
  <em>
  <br> Image 2.Circuit to include bluetooth module </em>
</p>

The Arduino program was then modified to support Bluetooth communication. Dr. Jarro provided the following code snippets for the integration of Bluetooth into the code. 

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

The mobile application was then duplicated and modified to support Bluetooth communication. An image for a template given in the lab manual can be seen below.  

<p align="center">
<img width="561" height="575" alt="Screenshot 2026-03-23 at 2 27 53 PM" src="https://github.com/user-attachments/assets/7ecdcddc-632f-428d-a307-72dc32563b7c" />
<br>
  <em>
  <br> Image 3. block format for bluetooth app without cable connection </em>
</p>
<p align="center">

While we began work on this step, we were unable to finish during lab time. 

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

Using this code, we were able to move on to developing the app. In order to line up with what we had established as the serial monitor commands in lab 6, we decided that our app would simply have buttons for the forwards, backwards, left, and right directions as well as fast, medium, slow, and stop directions, all of which corresponded to the established meaningful strings f, b, l, r, fast, med, slow, and stop that would usually be input via the serial monitor window. Here is our block coding from part 1 of the lab:

<p align="center">
<img width="417" height="595" alt="Screenshot 2026-03-23 at 7 20 33 PM" src="https://github.com/user-attachments/assets/8b3f48b7-55ea-4cd2-8159-2d76219f7aff" />
<br>
  <em>
  <br> Image 4. block format for bluetooth app with cable connection *we actually used</em>
</p>

The user interface of the app looked like this:

<p align="center">
<img width="365" height="617" alt="Screenshot 2026-03-23 at 7 21 09 PM" src="https://github.com/user-attachments/assets/0c5e4943-0232-4b6f-8c1e-12769249c5e5" />
<br>
  <em>
  <br> Image 5. App interface</em>
</p>

In the block coding, we set each button to correspond with global direction/speed being set to the string value that the code uploaded onto the Arduino would turn into motor values. When the user clicks the "send info" button, the set direction/speed are written, and the car will move accordingly.

After showing that the app works to control the car in all directions and speeds, we next tried to integrate a Bluetooth module to wirelessly control the circuit. First, we wired the module into the circuit. 

<p align="center">
<img width="315" height="327" alt="Screenshot 2026-03-23 at 7 38 34 PM" src="https://github.com/user-attachments/assets/623ea155-4878-411c-92a9-69b2ae2d9178" />
<br>
  <em>
  <br> Image 6. Bluetooth module circuit</em>
</p>

After adding the module to the circuit, we integrated the code segments for the Bluetooth module into our code. After inserting the segments, our code looked like this:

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

<p align="center">
<img width="299" height="522" alt="Screenshot 2026-03-23 at 7 18 13 PM" src="https://github.com/user-attachments/assets/077bb6a1-753b-43b5-999c-6044c425876d" />
<br>
  <em>
  <br> Image 7. The non-working block coding as it was when we left the lab. </em>
</p>

However, we ran out of time before we were able to get the wireless controller working, and while the app could be successfully uploaded to the mobile device, pressing the buttons and attempting to send the directions to the car did not work.

# Discussion
The objective of this lab was to develop a mobile application capable of controlling a robot and to extend this functionality from wired communication to wireless Bluetooth communication. Before anything was done with the app and its interface, we determined that the minimum speed input needed to move the car with the battery pack connected was 100. Overall, partial success was achieved. The robot was successfully assembled and verified to respond to directional commands through the Arduino Serial Monitor, and the mobile app developed using MIT App Inventor 2 was able to control the robot when connected by wire.

The successful wired control indicates that the logic used for transmitting commands was sound. The motor control functions responded appropriately to these inputs, and the inclusion of multiple speed settings allowed for more flexible operation. The function to stop the car when a surface was detected 10cm in front of it worked as intended.

However, the transition to Bluetooth communication introduced challenges that prevented full completion of the lab. Although the  module was correctly wired and additional code was integrated to handle Bluetooth serial communication, the system did not successfully establish reliable wireless control. Given some more time, we likely would have been able to iron out any issues with the code integration and the block coding.

# Conclusion

Despite not being able to complete the lab in time, it was very informative. While we were unable to successfully integrate the Bluetooth module for true wireless control, we were able to create a successful wired remote app and gained valuable experience in using block coding to communicate with an Arduino. The knowledge gained in this lab will be very useful for any future app integration that we may need to build in the future. 