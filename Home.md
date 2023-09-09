# Welcome to the XLR8_protomac webpage!
<img width="500" alt="Screenshot 2023-09-08 at 5 21 40 PM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/546c2fae-647c-4150-90fc-1ddfdd81348f">

## This website is a brief overview of our XLR8 journey, and it also contains numerous resources that can assist you in creating your own bot.
 
## Team name : Protomac 

**What makes us special :** 

- Exceptional design
- We modified the pre-written code by implementing innovative concepts to create a new code that enables the bot to move in 360 degree.(any direction)
- in-built charging port on the bot
- Additional grip on the tyres that improves friction
- Strong & Compact body


## OUR MODIFIED CODE :

1. [special code-1.txt](https://github.com/vavilalachidvilas/XLR8_protomac/files/12564812/special.code-1.txt)

2. [speccial code-2.txt](https://github.com/vavilalachidvilas/XLR8_protomac/files/12564808/speccial.code-2.txt)


 


**Our journey with XLR8 :**


<img width="500" alt="Screenshot 2023-09-09 at 4 33 35 AM"
 src= "https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/86bdf1dc-a643-4d7a-a3c0-22c6a805f1e6">
 



- We were all freshies with no prior experience in any of the areas( mechanical, electrical, and coding). However, we embarked on a learning journey and employed creative problem-solving to develop our own code for the robot, resulting in a bot with an exceptional design.


 https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/b61f7781-4ca0-492b-af1b-18bb0ca26230

- The new code we designed has empowered our robot to maneuver in a curved trajectory, allowing it to move in various directions within a 360-degree range. This capability sets our robot apart from others, which can typically only move in four predefined directions.The below video shows our bot moving in north west and north east directions

https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/1a3f1a40-1d7a-489d-b105-1a959eba6eb9

- Our robot features a built-in charging port, eliminating the need to remove the battery for recharging. This approach not only saves a significant amount of time but also reduces the overall effort required.


<img width="400" alt="IMG_6711"
 src= "https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/0721a100-7ced-48bc-8dee-77395a36c341"> 


- We also added grip to the tyres to increase the friction, this helped us to clear the bridge obstacle in 5 seconds , whereas other teams with tyres of dimension 7*4 were unable to clear the bridge obstacle.



https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/d8753458-3a0f-42c3-a108-120e92b446c4



 ## Motivation for our idea:
- We were trying to figure out what makes our bot better than others.Then, we realised that the basic pre-written code lets it move only in four directions. This limited its ability to move around freely. So, we decided to create a new code that would let it move in any direction we wanted, thus increasing its flexibility and helps in clearing obstacles quickly.
- We encountered another challenge; our bot struggled to ascend inclines. To address this issue, we considered equipping the tires with a  better grip to enhance friction, thereby enabling it to climb more effectively.Through a combination of creativity and hard work, we successfully revamped our bot, resulting in a visually appealing and compact design.
- Initially, charging the bot required us to repeatedly detach and reattach the battery wires to the charger pin, which proved to be a time-consuming task. So, we incorporated an inbuilt charger pin into the bot, simplifying the process to a mere plug-in and plug-out operation.


# Resources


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




- <img width="350" alt="Screenshot 2023-09-09 at 4 33 35 AM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/49ccc292-6ed4-4fe2-a329-ad4b9afed4f3">



- <img width="350" alt="Screenshot 2023-09-09 at 4 34 24 AM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/5289a8ff-8241-443d-ad87-f98d9afb9e3e">

- <img width="350" alt="Screenshot 2023-09-09 at 4 41 33 AM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/4a64184d-bc32-44bb-8556-ce1fd271e6ff">



## 2. How to design Chassis: 
 First we need to understand how are wheels and motors connected to chassis. The answer is : they are connected through L-clamps, we fit L clamps to chassis by drilling holes, and then fit motors and wheels to L-clamps. So first decide about the dimensions of you chassis and then decide about where to drill the holes for L-clamps (use exact dimensions), and how much should the size of hole be (be careful to keep the hole size exactly same as screw size, else the fitting wont be perfect)
 
To begin, first lets understand how the motors are affixed to the chassis. Here's the solution: they are linked through L-clamps. We attach these L-clamps to the chassis by drilling holes, and then secure the motors onto these L-clamps.

Therefore, the initial step involves determining the dimensions of your chassis. Subsequently, you must decide precisely where to position the holes for the L-clamps, adhering to the exact dimensions. Equally important is ensuring that the size of the holes matches the size of the screws precisely, as any deviation may result in imperfect fitting.

## 3. Electrical connections:

- Just refer to the below webpage to understand how to connect the MPU6050 to ESP01 (through soldering) and also to understand how to connect ESP32 to L298N(motor driver) through wires(soldering not required) .

https://erc-23-24.notion.site/Circuit-diagrams-0464d1d87670471dbde9439c579e046e


- During the construction of our bot, I had a doubt about how to provide power supply to the ESP32 and the MPU6050. Here's the solution:
1.The ESP32 receives its power from the motor driver, which, in turn, is powered by the battery.
2.The ESP32 features two pins, VIN and GND. To establish the connection, link the GND of the ESP32 to the GND of the motor driver. You can achieve this by using a female-to-female connector, cutting it on one end, and employing it accordingly.
3.Similarly, connect the VIN of the ESP32 to the 5V supply outlet of the motor driver.
4.The positive terminal of the battery should be connected to the 12V port of the motor driver, while the negative terminal of the battery should be linked to the GND of the motor driver.

- MPU6050 gets power from ESP01, and ESP01 gets power from a 3.7V battery. Connect the positive terminal of 3.7V battery to VCC of ESP01, and negative terminal to GND of ESP01 using soldering. Now perform all the remaining connections as shown in above link and it will all be done. 

- If you have issue with soldering , then instead use breadboard for preparing controller.

## Team photos and videos:

<img width="400" alt="IMG_6090"
 src= "https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/0c564f42-9d54-42e9-b1a4-19a93ecfa04d">

<img width="400" alt="IMG_6028"
 src= "https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/2b355d23-eb5e-48ca-aef6-4b824624ce3b">

[Video of our bot finishing the last football obstacle](https://youtube.com/shorts/t3VmcVEQD7o?feature=shared)

[Video of our XLR8 bot](https://youtube.com/shorts/8pjuXT1Jol8?feature=shared)




