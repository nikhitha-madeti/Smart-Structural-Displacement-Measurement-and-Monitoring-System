Smart Structural Displacement Measurement and Monitoring System

A Low-Cost ESP32-Based Bridge Deflection Monitoring Prototype

1. Project Description

The Smart Structural Displacement Measurement and Monitoring System is an electronics-based STEM project designed to demonstrate how the displacement or deflection of a miniature bridge can be monitored using ultrasonic sensing technology.

The system uses an ESP32 microcontroller and an HC-SR04 ultrasonic sensor to measure changes in the position of a bridge when different loads are applied. LEDs and a buzzer provide alerts based on the measured displacement.

2. Project Overview

Bridges and other structures may experience displacement or deformation when loads are applied. Monitoring these changes helps engineers understand structural behaviour.

This project demonstrates a simple, low-cost monitoring system using embedded technology.

Main Objectives:

- Measure bridge deflection using an ultrasonic sensor.
- Calculate displacement from an initial reference position.
- Indicate structural status using LEDs.
- Generate an audio alert when displacement reaches a set threshold.

Recommended Grade: 8–10

Industry Connection: Civil Engineering, Structural Engineering and Smart Infrastructure.

3. System Architecture Flow

       Load Applied to Bridge
                 |
                 v
        Miniature Bridge Model
                 |
                 v
        HC-SR04 Ultrasonic Sensor
                 |
                 v
           ESP32 Controller
                 |
                 v
       Displacement Calculation
                 |
                 v
        Threshold Comparison
                 |
          +------+------+ 
          |      |      |
          v      v      v
         SAFE  WARNING DANGER
          |      |      |
          v      v      v
        Green  Yellow   Red LED
         LED    LED    + Buzzer

Working Formula:

Displacement = Reference Distance − Current Distance

4. Hardware and Technologies Used

Hardware Components

- ESP32 Development Board
- HC-SR04 Ultrasonic Sensor
- Green LED
- Yellow LED
- Red LED
- Buzzer
- 220Ω resistors (3)
- 1kΩ resistors (2)
- Breadboard
- Jumper wires
- USB cable
- Cardboard or foam board
- Ice-cream sticks
- Small weights

Technologies Used

- Embedded Systems
- Ultrasonic Sensing
- Microcontroller Programming
- Arduino IDE
- ESP32 GPIO Interfacing
- Structural Displacement Monitoring

5. Key Features

- Low-cost structural displacement monitoring prototype.
- Real-time distance measurement.
- Automatic displacement calculation.
- Three-level status indication: Safe, Warning and Danger.
- Visual alerts using LEDs.
- Audio alerts using a buzzer.
- Simple and student-friendly construction.

6. Why Is This Project Special?

- Combines Electronics and Civil Engineering concepts.
- Demonstrates a real-world structural monitoring application.
- Uses affordable and easily available components.
- Helps students understand how sensors and microcontrollers work together.
- Provides practical knowledge of smart infrastructure and structural monitoring.

Note: This is an educational miniature model and not a certified bridge safety monitoring system.

7. Most Useful In

- STEM education for school students.
- Civil and Structural Engineering demonstrations.
- Bridge deflection experiments.
- Sensor-based measurement learning.
- Embedded Systems demonstrations.
- Understanding smart infrastructure concepts.

8. Source Code

The ESP32 program is developed using Arduino IDE.

Source Code File:

"Arduino_Code/Smart_Structural_Monitoring.ino"

Program Operations

1. Reads distance using the HC-SR04 ultrasonic sensor.
2. Stores the initial distance as a reference value.
3. Calculates displacement.
4. Compares displacement with predefined thresholds.
5. Controls LEDs and the buzzer according to the detected status.
6. Displays sensor readings through the Serial Monitor.

9. Project Images

Add actual photographs of the completed prototype in the "Prototype_Photos/" folder.

Suggested Photographs

- Complete miniature bridge model.
- ESP32 and sensor connections.
- HC-SR04 sensor mounting arrangement.
- Prototype under different loads.
- Final working prototype.

10. Learning Outcomes

Through this project, students can learn:

- Basic concepts of structural displacement and bridge deflection.
- Ultrasonic distance measurement.
- ESP32 programming and interfacing.
- LED and buzzer control.
- Sensor calibration and measurement.
- Basic electronic circuit connections.
- Practical problem-solving skills.
- Applications of electronics in Civil Engineering.

11. Installation Instructions

Software Setup

1. Download and install Arduino IDE.
2. Open Arduino IDE.
3. Install the ESP32 board package using Boards Manager.
4. Connect the ESP32 to the computer using a USB cable.
5. Select the correct ESP32 board and COM port.
6. Open the project ".ino" source code.
7. Upload the program to the ESP32.
8. Open Serial Monitor at 115200 baud to view sensor readings.

Hardware Setup

1. Build a miniature bridge using cardboard, foam board or ice-cream sticks.
2. Mount the HC-SR04 sensor below the centre of the bridge.
3. Connect the sensor, LEDs and buzzer to the ESP32.
4. Check all connections and common ground.
5. Power the ESP32 through USB.
6. Apply small loads gradually and observe displacement readings and alerts.

12. Wiring Components

HC-SR04 to ESP32

HC-SR04 Pin| ESP32 Pin
VCC| 5V
GND| GND
TRIG| GPIO 5
ECHO| GPIO 18 through voltage divider

Important: The HC-SR04 ECHO output is approximately 5V. Use two 1kΩ resistors as a voltage divider before connecting it to the ESP32 GPIO.

LED Connections

LED| ESP32 GPIO
Green LED| GPIO 25
Yellow LED| GPIO 26
Red LED| GPIO 27

Connect each LED through a current-limiting resistor.

Buzzer Connection

Buzzer Pin| ESP32 Pin
Positive| GPIO 14
Negative| GND

13. Troubleshooting

Problem| Possible Solution
Sensor shows zero distance| Check TRIG and ECHO connections.
Incorrect distance readings| Check sensor alignment and remove nearby obstacles.
ESP32 does not upload code| Check USB cable, board selection and COM port.
LEDs are not glowing| Check LED polarity, resistors and GPIO connections.
Buzzer is not working| Check buzzer polarity and connection.
Displacement readings fluctuate| Keep the sensor fixed and average multiple readings.
No displacement is detected| Check whether the bridge moves enough for the sensor to detect a change.

14. Feedback and Contributions

Suggestions and feedback are welcome!

If you have ideas to improve the project, such as adding an OLED display, wireless monitoring or data logging, feel free to share them.

Contributions and improvements are welcome.

15. GitHub Tags

"ESP32" "Arduino" "Ultrasonic-Sensor" "Structural-Health-Monitoring" "Bridge-Monitoring" "Displacement-Measurement" "Embedded-Systems" "STEM-Education" "Civil-Engineering" "IoT" "Smart-Infrastructure"

---

Project Status: Prototype development and testing – update this section after completing the physical model and testing.

Developed as an educational STEM prototype connecting Electronics and Structural Engineering.
