# Welcome to the XLR8_protomac webpage!
<img width="509" alt="Screenshot 2023-09-08 at 5 21 40 PM" src="https://github.com/vavilalachidvilas/XLR8_protomac/assets/136698583/546c2fae-647c-4150-90fc-1ddfdd81348f">

## This website is a brief overview of our XLR8 journey, and it also contains numerous resources that can assist you in creating your own bot.
 
## Team name : Protomac 

**What makes us special :** 

- Exceptional design
- We developed our own code by implementing innovative concepts
- in-built charging port on the bot
- Additional grip on the tyres that improves friction




**Our journey with XLR8 :**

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
1. Logics first: We are going to control our bot through an orientation sensor,its like if you orient it towards right then bot moves to right, if you orient it forward then bot moves forward. So , we need to take data from orientation sensor and use it to somehow control the bot. The method is: Data goes from MPU6050 (the orientation sensor) to ESP01(its like a micro computer), now ESP01 uses Wifi to transmit the data to ESP32 which is present on the bot(whereas ESP01 is present on the controller). ESP32 is also a micro computer . ESP32 will then analyse the data and give the final output to motor driver L298N. Motor driver will pass on that information to the motors and thus our bot will move in our required direction.
What is a motor driver: The general motors that we use have only one fixed rotation speed, then how do we make them go at different speeds so that our bot can go in different directions? This is where we use Differential drive mechanism and H-bridge.A H-bridge basically inverts the power supply to motor , so motor starts rotating in opposite direction. Then how to control speed of motor: We need to repeatedly turn on and turn off motor at specific time intervals , so that at an average the speed gets changed. (Max speed)*(effective time)/total time = effective speed. All these information of how much should the time breaks be, and which direction should a particular motor run is given by motor driver to the motor, and for motor driver the information comes from ESP32, for ESP32 information came from ESP01 which is present on controller, and ESP01 got its information from MPU6050 . This is the whole chunk.

What is soldering : Lets take an example, If you want to transfer data from MPU6050 to ESP01, then you need to connect them through wires, but we have to use a lot of wires, complexity increases, and it gets confused, thats why instead of wires, we use solder. If a wire joins points A and B in some circuit, then instaed of using wires we can use Solder to connect points A and B, so soldering is basically a replacement of wires to make t look compact. You can compare our initial controller (used wires) with final controller(used soldering)


