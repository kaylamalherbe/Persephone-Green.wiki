Welcome to the Persephone-Green wiki!
# Milestone Project Plan

## Project title
Gesture-Controlled Interface for remote Score board control \
Short title: Persephone-Green \
Project Topic: G) Prac Extension Topics \
Gesture recognition system using Machine Learning Classification to control smart LED score board. 

## Scenario Description
On local sporting fields, there are often cases where fans and players are left in the dark in terms of the game’s score and match time, usually due to the lack of scoring volunteers. 

The proposed solution is a Gesture-Controlled Interface for remote score board control. This would consist of a wearable device worn by the referee, which would connect to a wireless system to recognise the hand gestures of the device to control a smart LED scoreboard. The wearable device will be the M5Core2 board which has onboard sensors, including an accelerometer and gyroscope, will be used to measure data to indicate the gestures. The data will be processed through a machine learning algorithm to classify the type of movements signalled by the user. This classification will be used to send signals to the Smart LED Board to display scores and other game information. Specifically, this project will be applied to Rugby games and the scoring system attach to this sport.

The wireless system will consist of a base node, a PC node, the wearable device and the RGB LED matrix. All boards will wirelessly communicate through bluetooth and HTTPs protocols.


## Required Devices
- Wearable device: M2Core5 with accelerometer and gyroscope 
- Base node: nrf52840dk 
- Accuator: RGB LED Matrix
- Mobile node: Disco
Web-dashboard: Tago.io

## System Integration
The system integrates two key motion sensors: an accelerometer and a gyroscope, providing full sensor coverage for tracking movement and orientation. \
The accelerometer measures linear acceleration along the X, Y, and Z axes, typically in units of meters per second squared (m/s²). This data allows the system to determine changes in velocity and direction of movement in 3D space. \
The gyroscope measures angular velocity, or how fast the device is rotating around each axis, usually in degrees per second (°/s) or radians per second (rad/s). This rotational data enables the system to detect changes in orientation and maintain accurate heading information over time. \
These two will be inputs will be combined within the ML model to produce a classification of the movement. As no position vectors are required there is more requirement for datafusion for precise coordinates. 

## Block Diagram
![image](https://github.com/user-attachments/assets/e3a456c3-2b21-4081-bde4-ef9bf62e26fb)

## Message Protocol Diagram
![image](https://github.com/user-attachments/assets/f77c80b5-044c-4f55-8534-b18d015d9e5f)

![image](https://github.com/user-attachments/assets/120b5a10-4d29-4501-8cba-6891dbe37d88)

![image](https://github.com/user-attachments/assets/fc5dc9f7-2ee5-4578-89fe-1bdf261ad1e5)


## KPIs
Deliverables and Key Performance Indicator (5 KPIs)
1. System includes a wearable accelerometer and gyroscope sensor that can collect and send data to the base node.
2. Machine Learning classification is implemented to classify at least 3 gesture patterns using kNN model on the accelerometer data.
3. LED screen (actuator) is updated according to classification of sensor data and can show team scores and penalties
4. System is wireless and nodes can communicate using bluetooth and https protocols
5. Visualisation of data is displayed through [Tago.io](http://tago.io/) dashboard which will include accelerometer data being received, recognised classified gestures and current expected LED screen status.


## Algorithm Schemes
Machine learning approach
Supervised machine learning will be implemented through the Random Forest algorithm to determine the classification of collected data. This is ideal for the sensors we have chosen (accelerometer and gyroscope) as it has the ability to handle noisy or nonlinear sensor readings which makes this algorithm more robust in real world practical applications.The process of building multiple decision tress and combining their outputs is ideal for our pattern recognition task, especially for data within a time series where gestures are a combination of movements over a time frame.  Additionally, it requires relatively little hyperparameter tuning and performs well even with limited datasets, making it a practical and efficient choice for real-time or resource-constrained systems. 

## DIKW Pyramid Abstraction
![image](https://github.com/user-attachments/assets/f39410e5-eb93-48c2-a64d-0a76690fee6f)

## Gantt Chart
<img width="431" alt="image" src="https://github.com/user-attachments/assets/dccee896-e12d-4c71-bbda-616776070fb3" />


## Team roles
Kayla Malherbe - Project Manager and Machine Learning Engineer & Data Analyst \
As the project manager, I will coordinate deadlines, task allocation and ensure communication in the team. As the Machine learning lead and data analyst I will handle creating the ML model and orchestrate the collection of data to train the model as well as evaluating the success of the model through data analytics. Important analytics will also be displayed through a dashboard, which I will design.

Erik Crispin - Embedded Systems Engineer & Sensor Integration Lead \
As the sensor integration lead, it will be my responsibility to retrieve and manage sensor data on the wearable node. This includes processing the data to filter unrealistic data and packaging for reliable bluetooth transfer to the base node. I will also manage writing to the LED screen from the actuator node to display score and general game information.

Lillian Kolb - Communication Protocol Lead & Systems Architect \
As node communications lead, I will be in charge of receiving Bluetooth data containing sensor data, and transporting said data to appropriate nodes within the system. This encompasses Bluetooth communication between the base, mobile and actuator node, UART communication between the base and PC node and HTTP communication between the PC node and web dashboard. 

## Poster  
![image](https://github.com/user-attachments/assets/e8336f07-7d63-4954-ba5a-fd4b4e891f95)  
