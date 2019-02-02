# Gathering pertinent information
## INTRODUCTION
A Robot is an electro-mechanical system that is operated by a computer program. Robots can be autonomous or semi-autonomous.An autonomous robot is not controlled by human and acts on its own decision by sensing its environment.
Majority of the industrial robots are autonomous as they are required to operate at high speed and with great accuracy.
But some applications require semi-autonomous or human controlled robots.
Some of the most commonly used control systems are voice recognition, tactile or touch controlled and motion controlled.
[[1]](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)
![](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)


Gesture Based Robotics (also known as Accelerometer Controlled Robotics) deals with robots which involve human-machine interaction - where a robot is controlled through hand movements sensed by an accelerometer. The  Gesture Controlled Robot is based on Arduino Nano, MPU6050, RF Transmitter-Receiver Pair and L293D Motor Driver.

Instead of using a remote control with buttons or a joystick, the gestures of the hand are used to control the motion of the robot.

The project is based on wireless communication, where the data from the hand gestures is
 transmitted to the robot over RF link (RF Transmitter – Receiver pair).
[[2]](https://howtomechatronics.com/wp-content/uploads/2018/09/Arduino-Robot-Arm-3D-Model.jpg)
![robotic arm](https://howtomechatronics.com/wp-content/uploads/2018/09/Arduino-Robot-Arm-3D-Model.jpg)


## Existing solutions to the problem:
 1. Manually fixing nuts and bolts.
 2. Using tensioners/fasteners
 3. Using adhesives
 
## DIY Projects:
1. Gestured based robot.
2. Mobile robot.
3. Bluetooth robot.
4. Maze solver robot.
5. Sensor guided robot.
6. Voice controlled robot.
7. Ball tracking robot.


## Components and sub-components required:
Sl No| Electrical components |Mechanical components
-|-|-
1.| Arduino UNO | Acrylic sheets
2.| Jumping wires | Robotic claw
3.| Relay module | Tilt bracket
4.| DC geared motor | Buttons
5.| Bluetooth module | Glove
6.| Accelerometer | Regular RC wheels
7.| Sensors 

## Mechanism of electrical components                    

## 1.Arduino UNO:                                                    
  The Arduino UNO is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits.The board has 14 Digital pins, 6 Analog pins, and programmable with the Arduino IDE (Integrated Development Environment) via a type B USB cable. It can be powered by a USB cable or by an external 9 volt battery, though it accepts voltages between 7 and 20 volts. It is also similar to the Arduino Nano and Leonardo. The hardware reference design is distributed under a Creative Commons Attribution Share-Alike 2.5 license and is available on the Arduino website. Layout and production files for some versions of the hardware are also available. "Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE).The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases.The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform.The ATmega328 on the Arduino Uno comes preprogrammed with a bootloader that allows uploading new code to it without the use of an external hardware programmer. It communicates using the original STK500 protocol. The Uno also differs from all preceding boards in that it does not use the FTDI USB-to-serial driver chip. Instead, it uses the Atmega16U2 (Atmega8U2 up to version R2) programmed as a USB-to-serial converter.                                                     

Arduino[[3]](https://user-images.githubusercontent.com/46950879/52070195-48577200-25a6-11e9-87be-e1fd8fb60ee9.PNG)



![arduino](https://user-images.githubusercontent.com/46950879/52070195-48577200-25a6-11e9-87be-e1fd8fb60ee9.PNG)

## 2.Jumping wires:

Stranded 22AWG jump wires with solid tips.
A jump wire (also known as jumper wire, or jumper) is an electrical wire, or group of them in a cable, with a connector or pin at each end (or sometimes without them – simply "tinned"), which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components, without soldering.        
Jumping wire[[4]](https://user-images.githubusercontent.com/46950879/52070773-99b43100-25a7-11e9-8f47-0f97270893aa.PNG)


![jumping wire](https://user-images.githubusercontent.com/46950879/52070773-99b43100-25a7-11e9-8f47-0f97270893aa.PNG)

## 3.Relay module:
The DFRobot Single Relay blocks the number of electronic modules. It can be used in interactive projects. This relay shield uses Omron G5LA high-quality relay. It can also be used to control the lighting, electrical and other equipments. The modular design makes it easy to expand with the Arduino board (not included). The Relay output state by a light-emitting diode. It can be controlled through the digital IO port, such as solenoid valves, lamps, motors and other high current or high voltage devices.                                    
Relay module[[5]](https://user-images.githubusercontent.com/46950879/52071628-670b3800-25a9-11e9-8709-dc662ee96425.png)

![image](https://user-images.githubusercontent.com/46950879/52071628-670b3800-25a9-11e9-8709-dc662ee96425.png)

## 4.DC Geared motor:
A geared DC Motor has a gear assembly attached to the motor. The speed of motor is counted in terms of rotations of the shaft per minute and is termed as RPM .The gear assembly helps in increasing the torque and reducing the speed. Using the correct combination of gears in a gear motor, its speed can be reduced to any desirable figure. This concept where gears reduce the speed of the vehicle but increase its torque is known as gear reduction.[30]. A coil of wire with a current running through it generates an electromagnetic field aligned with the center of the coil. The direction and magnitude of the magnetic field produced by the coil can be changed with the direction and magnitude of the current flowing through it. A simple DC motor has a stationary set of magnets in the stator and an armature with one or more windings of insulated wire wrapped around a soft iron core that concentrates the magnetic field. The windings usually have multiple turns around the core, and in large motors there can be several parallel current paths. The ends of the wire winding are connected to a commutator. The commutator allows each armature coil to be energized in turn and connects the rotating coils with the external power supply through brushes.                                   

DC motor[[6]](https://user-images.githubusercontent.com/46950879/52071806-c10bfd80-25a9-11e9-9715-0966c8674cb4.png)
                  
![image](https://user-images.githubusercontent.com/46950879/52071806-c10bfd80-25a9-11e9-9715-0966c8674cb4.png)

## 5.Bluetooth module:
HC‐05 module is an easy to use Bluetooth SPP (Serial Port Protocol) module,designed for transparent wireless serial connection setup. The HC-05 Bluetooth Module can be used in a Master or Slave configuration, making it a great solution for wireless communication. This serial port bluetooth module is fully qualified Bluetooth V2.0+EDR (Enhanced Data Rate) 3Mbps Modulation with complete 2.4GHz radio transceiver and base band. It uses CSR Bluecore 04‐External single chip bluetooth system with CMOS technology and with AFH (Adaptive Frequency Hopping Feature). The Bluetooth module HC-05 is a MASTER/SLAVE module.By default the factory setting is SLAVE. The Role of the module (Master or Slave) can be configured only by AT COMMANDS. The slave modules cannot initiate a connection to another Bluetooth device, but can accept connections. Master module can initiate a connection to other devices. The user can use it simply for a serial port replacement to establish connection between MCU and GPS, PC to your embedded project, etc.

Bluetooth module[[7]](https://user-images.githubusercontent.com/46950879/52073248-1564ac80-25ad-11e9-8cdb-848c71ddf428.png)
![image](https://user-images.githubusercontent.com/46950879/52073248-1564ac80-25ad-11e9-8cdb-848c71ddf428.png)

## 6.Accelerometer:
An accelerometer measures proper acceleration, which is the acceleration it experiences relative to freefall and is the acceleration felt by people and objects. Put another way, at any point in spacetime the equivalence principle guarantees the existence of a local inertial frame, and an accelerometer measures the acceleration relative to that frame. Such accelerations are popularly denoted g-force; i.e., in comparison to standard gravity.

An accelerometer at rest relative to the Earth's surface will indicate approximately 1 g upwards, because any point on the Earth's surface is accelerating upwards relative to the local inertial frame (the frame of a freely falling object near the surface). To obtain the acceleration due to motion with respect to the Earth, this "gravity offset" must be subtracted and corrections made for effects caused by the Earth's rotation relative to the inertial frame.
Accelerometer[[8]](https://user-images.githubusercontent.com/46950879/52073868-93758300-25ae-11e9-82c8-0cfdde042286.PNG)
![accelerometer](https://user-images.githubusercontent.com/46950879/52073868-93758300-25ae-11e9-82c8-0cfdde042286.PNG)

## 7.Sensors:
In the industrial and automation world, machines need sensors to provide them with the required information to execute a proper operation. A lot of sensors can be added to different robots to increase their adaptability. We see a lot of collaborative robots having integrated force torque sensors and cameras in order to have a better perspective on their operations and also to provide the safest workspace. This made us think it would be a good thing to enumerate the different sensors that can be integrated into a robotic cell. 
Sensors[[9]](https://user-images.githubusercontent.com/46950879/52141224-0815f380-267b-11e9-9c31-5929474f7e1d.PNG)
![sensor](https://user-images.githubusercontent.com/46950879/52141224-0815f380-267b-11e9-9c31-5929474f7e1d.PNG)


## Mechanism of Mechanical components
## 1.Acrylic sheet:
   Cast acrylic sheet is a material with unique physical properties and performance characteristics. It weighs half of the finest optical glass, yet is equal to it in clarity and is up to 17 times more impact resistant. Cast acrylic sheet is made with 250 colors, in thicknesses from .030" to 4.25' and can transmit ultraviolet light or filter it out. Aircraft manufacturers use Cast Acrylic sheet in jets and helicopters. Because of its light and energy transmission properties architects find Cast acrylic sheet ideal for skylights, sun screens, fascia panels and dome structures . Cast acrylic sheet responds to temperature changes by expanding or contracting. Cast acrylic sheet is much more flexible than glass or many other building materials. When using large sheets for windows, it is important that channels be deep enough to provide support against high winds.       
Arcylic sheet[[10]](https://user-images.githubusercontent.com/46950879/52073412-73918f80-25ad-11e9-8c0e-b5815c05c234.png)

![image](https://user-images.githubusercontent.com/46950879/52073412-73918f80-25ad-11e9-8c0e-b5815c05c234.png)

## 2.Robotic claw:
 Robotic arm is a type of mechanical arm,which works with similar functions as a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of it are connected by joints allowing either rotational motion or translational (linear) displacement. The links it can be considered to form a kinematic chain. The terminus of the kinematic chain  is called the end effector and it is analogous to the human hand.
Robotic arm[[11]](https://user-images.githubusercontent.com/46950879/52078948-8068b000-25ba-11e9-80fc-0cb67620d99a.PNG)
![robotic claw](https://user-images.githubusercontent.com/46950879/52078948-8068b000-25ba-11e9-80fc-0cb67620d99a.PNG)

## 3.Tilt brackets:
The Pan Tilt Bracket from Syrp allows you to create dynamic 2-axis and 3-axis time-lapse and real-time videos with varied combinations of Genie and Genie Minis. Two individual brackets are included: one to mount a Genie Mini in a vertical orientation onto a second Genie Mini (or Genie), and one to mount your camera. Used together, the two brackets allow you to use the base Genie/Genie Mini to control pan axis, with the vertically oriented Genie Mini controlling the tilt axis. For 3-axis movements, use with brackets in conjunction with a slider-mounted Genie.
Tilt bracket[[12]](https://user-images.githubusercontent.com/46950879/52080508-f1f62d80-25bd-11e9-841e-677935298aa7.PNG)
![tilt](https://user-images.githubusercontent.com/46950879/52080508-f1f62d80-25bd-11e9-841e-677935298aa7.PNG)

## 4.Pushbutton switch:
   Pushbutton switch consist of three parts:Actuators , Groves ,Stationary contacts.
The actuator extends towards the bottom of switch and emerges out as thin cylinder.It also consist of two stationary metal contact legs at the buttom.A groovy (a long narrow channel or funnel) shape is provided for easy mounting.
The external body of push button switches is made from polymer plastics and can have multiple shapes, sizes and output terminals depending upon its use.                                                                                                                                                                       
                               Pushbutton switch are used to send commands from transmitter to receiver for controlling the movement of wireless robotic vehicle. The receiver and two motor  used for movement of robot are interfaced to the microcontroller of the robotic vehicle.It has two states open and close.During the open state of the push button switch  the spring is at its rest state and the movable contact is not bridging the gap between stationary contacts. During closed state of the switch the spring is compressed enough so that the movable contact can connect to the stationary contacts and push button switch starts to conduct.
Pushbutton switch[[13]]![push button switch](https://user-images.githubusercontent.com/46950879/52140002-a1dba180-2677-11e9-8189-7e9b604e9af9.PNG)


## 5.Regular RC wheels
These will be used by the robot for its mobility.They give the grip for the device to move around easily.
Wheels[[14]](https://images-na.ssl-images-amazon.com/images/I/61QsH4-%2BziL._SX425_.jpg)
![](https://images-na.ssl-images-amazon.com/images/I/61QsH4-%2BziL._SX425_.jpg)

## 6.Glove
The glove consist of various sensors which capture physical data such as bending of fingers,hand movements etc.It consist of motion track ,such as a magnetic tracking device or inertial tracking device which captures the position/rotation data of the glove.Further the movements are interpreted by a software attached to glove using the data.  Gestures can then be categorized into useful information, such as to recognize sign language or other symbolic functions.
                                 Expensive high-end wired gloves are used to provide feedback with input provided in the form of touch.In this case the wired glove is used as an output device. But wired gloves are available at huge cost,
with the finger bend sensors and the tracking device having to be bought separately.

Gloves[[15]](https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/6/2016/04/04154728/SignAloud-gloves.jpg)
![](https://s3-us-west-2.amazonaws.com/uw-s3-cdn/wp-content/uploads/sites/6/2016/04/04154728/SignAloud-gloves.jpg)


 

## Direct solutions available for the need statement:

### 1.Gesture based Robotics

Gesture based robotics deals with robots that involve human-machine interaction – where the robot can be controlled through our hand movements. An accelerometer sensor can be used to control the robot’s movement which can detect the movement of our hand along 3 axes. By doing this project you will learn the concepts behind the accelerometer sensor, working of microcontrollers and their programming.

![gb](https://assets.skyfilabs.com/images/gesture_based_robotics_project_for_engineering_students.jpg)
[[16]](https://assets.skyfilabs.com/images/gesture_based_robotics_project_for_engineering_students.jpg)

To build a Gesture based Robotics Project you need 3 major components,

1. Microcontroller – It acts as the brain of the robot and controls the voltage given to the motors.
[[17]](https://www.elprocus.com/wp-content/uploads/2013/02/12.jpg)
![](https://www.elprocus.com/wp-content/uploads/2013/02/12.jpg)
2. ADXL 335 – It is the accelerometer sensor that can be used to detect the hand movement.
[[18]](http://www.hobbytronics.co.uk/image/cache/data/ht/sensors/adxl335-breakout-500x500.jpg)
![](http://www.hobbytronics.co.uk/image/cache/data/ht/sensors/adxl335-breakout-500x500.jpg)
3. DC Motors – It will be used to operate the robotic vehicle based on the output from the microcontroller.
[[19]](https://5.imimg.com/data5/KA/HR/MY-8716310/rs-775-7000rpm-12v-dc-motor-500x500.jpeg)
![](https://5.imimg.com/data5/KA/HR/MY-8716310/rs-775-7000rpm-12v-dc-motor-500x500.jpeg)



### 2.Mobile Robotics

Mobile robotics uses the DTMF or Dual Tone Multiple Frequency to control the robot movements. DTMF is simply the tone that you can hear when you dial the numbers in your mobile phone. Each number in the dialer will be assigned with a unique frequency and we can use that to control the robot’s movement. By building this project you will learn the concepts behind the DTMF technology, working of microcontrollers and their programming.

[[20]](https://assets.skyfilabs.com/images/mobile_robotics_project_for_engineering_students.jpg)
![bb](https://assets.skyfilabs.com/images/mobile_robotics_project_for_engineering_students.jpg)

3 major components are required to build the mobile robotics project,

1. Microcontroller – It acts as the brain of the robot and controls the voltage given to the motors
2. DTMF Module – It will be embedded in the robot and connected to a mobile via AUX cable
[[21]](https://roboindia.com/store/image/cache/catalog/Products/DTMF/DTMF-robot-robo-india-4-500x500.jpg)
![](https://roboindia.com/store/image/cache/catalog/Products/DTMF/DTMF-robot-robo-india-4-500x500.jpg)
3. DC Motors – It will be used to operate the robotic vehicle based on the output from the microcontroller

### 3.Bluetooth Robotics
Bluetooth Robotics Project for Engineering Students
Bluetooth controlled robotics involves the operation of robots in accordance with the signals sent from a smart phone using an Android Application and Bluetooth communication. Bluetooth communication will be used to establish a connection between the user and the system where a microcontroller will be used to process the signals. These kinds of robots have its applications varying from operating a remote vehicle to carrying out unmanned missions.

[[22]](https://image.ibb.co/eSX3F7/bluetooth_robotics_project.jpg)
![](https://image.ibb.co/eSX3F7/bluetooth_robotics_project.jpg)


To build this Smart Irrigation Project you will need 3 major components,

1. Microcontroller – It acts as the brain of the robot and controls the voltage given to the motors.
2. Bluetooth Module – It will be embedded in the robot & will be used to establish a communication channel between the robot and user.
[[23]](https://images-na.ssl-images-amazon.com/images/I/41wOWt0dBEL.jpg)
![](https://images-na.ssl-images-amazon.com/images/I/41wOWt0dBEL.jpg)
3. DC Motors – It will be used to operate the robotic vehicle based on the output from the microcontroller.

### 4.Sensor Guided Robotics Project
Sensors are one of the major components that is used extensively in robotics projects. By doing this project you can understand about the integration, calibration and testing of sensors. Here you can use IR sensors to detect the obstacles and program the robot to follow or avoid it. IR sensors can sense the Infra-red rays that will be emitted from obstacles and use that to send signals to the micro-controller.

Robot using ultrasonic sensor[[24]](https://5.imimg.com/data5/GC/MP/MY-6366772/be60144-arduino-based-robotic-kits-500x500.jpg)
![Robot using ultrasonic sensor](https://5.imimg.com/data5/GC/MP/MY-6366772/be60144-arduino-based-robotic-kits-500x500.jpg)


You need 3 major components to build this project,

1. Microcontroller – It acts as the brain of the robot and controls operation of the motors
2. IR sensors – It will be embedded in the robot & will be used to detect the objects in the path and send signals to the micro-controller
[[25]](https://5.imimg.com/data5/PH/XF/MY-45321773/ir-sensor-module-for-arduino-2f-rasberry-pi-500x500.jpg)
![](https://5.imimg.com/data5/PH/XF/MY-45321773/ir-sensor-module-for-arduino-2f-rasberry-pi-500x500.jpg)
3. DC Motors – It will be used to operate the robotic vehicle based on the output from the microcontroller.

### 5.WiFi controlled Robotics Project
WiFi has become an integral part of our lives today and the number of devices that are connected to the Internet keeps on increasing because of the advancements in this technology. This project will help you to understand the integration of the Internet and embedded technology. By doing this project you will a robot that can be operated remotely via a computer/ website using WiFi as the mode of communication. A WiFi module should be used to establish a connection between the robot and the user.

[[26]](https://i.ytimg.com/vi/3e4sASuxNYU/maxresdefault.jpg)
![](https://i.ytimg.com/vi/3e4sASuxNYU/maxresdefault.jpg)

###3 Major components are needed to build WiFi controlled Robotics Project,

1. Micro-controller – It acts as the brain of the robot and controls operation of the motors
2. ESP8266 WiFi Module – It will be embedded in the robot & will be used to establish connection between the micro controller and the embedded system
[[27]](https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/ESP8266/esp8266.jpg)
![](https://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/ESP8266/esp8266.jpg)


3. DC Motors – It will be used to operate the robotic vehicle based on the output from the micro-controller


## References:
 1. https://youtu.be/Lok8VrTdbIA
 2. https://www.instructables.com/id/GESTURE-controlled-Arduino-based-Rover/
 3. https://youtu.be/kRxLP5BdPQI
 4. https://youtu.be/bM5-nyeNjms
 5. https://youtu.be/Pnt2NY5J5Nk
 6. https://youtu.be/4oC9LkgmDWc
 7. https://www.pantechsolutions.net/blog/list-of-equipments-needed-for-setting-up-gesture-recognition-lab/amp/
 8. https://youtu.be/HFTlbwrAq-g
 9. https://youtu.be/W0yWIYlUgyE
 10. https://www.pantechsolutions.net/blog/top-10-gesture-recognition-projects/amp/
 11. https://www.skyfilabs.com/workshops/gesture-based-robotics
 12. http://www.engineersgarage.com/contribution/accelerometer-based-hand-gesture-controlled-robot
 13. http://www.robotplatform.com/howto/L293/motor_driver_1.html]
 14. T. Shiratori and J. K. Hodgins, ―Accelerometer-based user 
interfaces for the control of a physically simulated 
character‖, ACM Transactions on Graphics, vol. 27, no. 5, 
(2008), pp. 1–9.
 15. Luigi Lamberti & Francesco Camastra, ―Real-Time Hand 
Gesture Recognition Using a Color Glove‖, 16th 
international conference on Image analysis and processing: 
Part I (ICIAP), pp. 365-373, 2011
 16. C. Helen, H. Brian, and B. Richard, ―Sign language 
recognition,‖ in Visual Analysis of Humans. London, U.K.: 
Springer-Verlag, 2011, pp. 539–562. 



