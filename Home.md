# Welcome to the XLR8_protomac webpage!
<img width="509" alt="Screenshot 2023-09-08 at 5 21 40 PM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/546c2fae-647c-4150-90fc-1ddfdd81348f">

## This website is a brief overview of our XLR8 journey, and it also contains numerous resources that can assist you in creating your own bot.
 
## Team name : Protomac 

**What makes us special :** 

- Exceptional design
- We developed our own code by implementing innovative concepts
- in-built charging port on the bot
- Additional grip on the tyres that improves friction
- Strong & Compact body




**Our journey with XLR8 :**

- ![IMG_6150](https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/86bdf1dc-a643-4d7a-a3c0-22c6a805f1e6)
- 
![IMG_6711](https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/9e9f0ba3-4bdc-4801-8bb3-25154b97f1dc)


- We were all freshies with no prior experience in any of the areas( mechanical, electrical, and coding). However, we embarked on a learning journey and employed creative problem-solving to develop our own code for the robot, resulting in a bot with an exceptional design.

- The new code we designed has empowered our robot to maneuver in a curved trajectory, allowing it to move in various directions within a 360-degree range. This capability sets our robot apart from others, which can typically only move in four predefined directions.

- Our robot features a built-in charging port, eliminating the need to remove the battery for recharging. This approach not only saves a significant amount of time but also reduces the overall effort required.

- We also added grip to the tyres to increase the friction, this helped us to clear the bridge obstacle in 5 seconds , whereas other teams with tyres of dimension 7*4 were unable to clear the bridge obstacle.


 ## Motivation for our idea:
- We were trying to figure out what makes our bot better than others.Then, we realised that the basic pre-written code lets it move only in four directions. This limited its ability to move around freely. So, we decided to create a new code that would let it move in any direction we wanted, thus increasing its flexibility and helps in clearing obstacles quickly.
- We encountered another challenge; our bot struggled to ascend inclines. To address this issue, we considered equipping the tires with a  better grip to enhance friction, thereby enabling it to climb more effectively.Through a combination of creativity and hard work, we successfully revamped our bot, resulting in a visually appealing and compact design.
- Initially, charging the bot required us to repeatedly detach and reattach the battery wires to the charger pin, which proved to be a time-consuming task. So, we incorporated an inbuilt charger pin into the bot, simplifying the process to a mere plug-in and plug-out operation.


# Resources

- DIY, Build your own bot:

## 1. Logics first :
We intend to control our bot using an orientation sensor. Essentially, when we orient the sensor in a particular direction, the bot will respond accordingly and move in that particular direction, such as if we tilt to left side, then bot moves towards left. To achieve this, we need to extract data from the orientation sensor, the MPU6050, and employ it to control the bot. Here's the method to do it :

- Data initially originates from the MPU6050 (our orientation sensor).
- This data is then transmitted to the ESP01, which is also present on the controller along with MPU6050. ESP01 is a microcomputer. 
- The ESP01 utilises Wi-Fi to send this data to the ESP32, located on the bot (whereas the ESP01 is situated on the controller).
- The ESP32, also a microcomputer, analyses the data and generates the final output.
- The motor driver, L298N, receives this output from the ESP32.
- The motor driver then conveys this information to the motors, enabling the bot to move in the desired direction.
- Now, you may wonder about the role of a motor driver. In the context of our project, standard motors operate at a fixed rotation speed.      To enable the bot to move in various directions at different speeds, we employ a differential drive mechanism and an H-bridge. The H-bridge essentially reverses the power supply to the motor, causing it to rotate in the opposite direction.To control the motor speed, we must repeatedly turn the motor on and off at specific time intervals. This action, on average, alters the speed. We calculate the effective speed using the formula: (Maximum speed) * (Effective time) / (Total time).(where effective time is the time for which a motor is on).All the crucial information concerning what is the effective time intervals that a particular motor should run for so that it gets its desired speed and also information regarding direction of rotation of motor comes from the motor driver.

- What is soldering : Let's take an example: Suppose you want to transfer data from the MPU6050 to the ESP01. Traditionally, this would involve connecting them through wires, which can become quite intricate and confusing due to a lot of wires. So instead of using wires to connect them , we use solder to connect them.

In essence, when a wire connects points A and B within a circuit, instead of using physical wires, we use solder to establish this connection. Soldering serves as a more efficient and compact alternative to wiring.  See the below images ,you can compare our initial controller (wired connections) with final controller(used soldering instead of wires).




- <img width="453" alt="Screenshot 2023-09-09 at 4 33 35 AM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/49ccc292-6ed4-4fe2-a329-ad4b9afed4f3">



- <img width="360" alt="Screenshot 2023-09-09 at 4 34 24 AM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/5289a8ff-8241-443d-ad87-f98d9afb9e3e">

- <img width="502" alt="Screenshot 2023-09-09 at 4 41 33 AM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/4a64184d-bc32-44bb-8556-ce1fd271e6ff">



## 2. How to design our Chassis: 
 First we need to understand how are wheels and motors connected to chassis. The answer is : they are connected through L-clamps, we fit L clamps to chassis by drilling holes, and then fit motors and wheels to L-clamps. So first decide about the dimensions of you chassis and then decide about where to drill the holes for L-clamps (use exact dimensions), and how much should the size of hole be (be careful to keep the hole size exactly same as screw size, else the fitting wont be perfect)

## 3. Electrical connections:

- Just refer to the below webpage to understand how to connect the MPU6050 to ESP01 (through soldering) and also to understand how to connect ESP32 to L298N(motor driver) through wires(soldering not required) .

https://erc-23-24.notion.site/Circuit-diagrams-0464d1d87670471dbde9439c579e046e

- One extra thing I want to add is regarding power supply. During the making of our bot I had a doubt of how to give power supply to ESP32 and how to give power supply to MPU6050. The answer is: ESP32 gets power from motor driver, motor driver gets power from battery. ESP32 has two pins , VIN and GND. connect the GND of ESP32 to GND of motor driver(to do this take a female to female connector and cut it on one side, now use this) and in similar way connect VIN of ESP32 to 5V supply outlet of motor driver. The positive terminal of battery should be connected to 12V port of motor driver, and negative terminal of battery should be connected to GND of motor driver.

- MPU6050 gets power from ESP01, and ESP01 gets power from a 3.7V battery. Connect the positive terminal of 3.7V battery to VCC of ESP01, and negative terminal to GND of ESP01 using soldering. Now perform all the remaining connections as shown in above link and it will all be done. 

- If you have issue with soldering , then instead use breadboard for preparing controller.

Team photos and videos:


