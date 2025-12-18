# Automated-Barrier-Street-Lamp-Using-IR-Sensor.
An embedded system project that uses IR sensors to automatically control a road barrier and street lamps. The system detects vehicle presence to open/close the barrier and switches street lights ON/OFF to reduce energy consumption.
Automatic Barrier & Street Lamp Using IR Sensor
📌 Project Overview

This project demonstrates an automatic barrier and street lamp control system using IR sensors and a microcontroller. The system detects vehicle movement to automatically open and close a barrier, and controls street lighting based on presence detection to reduce energy consumption. It is designed for smart city, traffic management, and energy-efficient lighting applications.

 Features

Automatic barrier opening and closing

Smart street lamp control

Vehicle detection using IR sensors

Energy-efficient operation

Minimal human intervention

Low-cost and easy to implement

 Components Used

Microcontroller (Arduino / ESP32 / 8051)

IR Sensors

Servo Motor or DC Motor (for barrier)

LEDs or Street Lamp module

Motor Driver Module (L293D / L298N)

Power Supply

Connecting Wires

Breadboard / PCB

 Working Principle

IR sensors detect vehicle presence.

When a vehicle approaches:

The barrier opens automatically.

Street lamps turn ON.

After the vehicle passes:

The barrier closes.

Street lamps turn OFF after a delay.

This ensures safe traffic movement and reduced power wastage.

 Applications

Smart city infrastructure

Toll plazas

Parking systems

Railway crossings

Automatic street lighting

Traffic control systems

 Circuit Diagram

(Add your circuit diagram image here)

IR Sensor → Microcontroller → Motor Driver → Barrier Motor
                       → Relay/LED → Street Lamp

 Software Requirements

Arduino IDE / Embedded C Compiler

USB Cable for programming

Supported board drivers

 How to Run the Project

Connect all components as per the circuit diagram.

Upload the provided code to the microcontroller.

Power the system.

Place an object/vehicle in front of the IR sensor.

Observe automatic barrier movement and street lamp operation.

 Project Structure
Automatic-Barrier-Street-Lamp-IR/
│── code/
│   └── main.ino
│── circuit/
│   └── circuit_diagram.png
│── README.md

 Future Enhancements

Use IoT (Wi-Fi / GSM) for remote monitoring

Solar-powered street lamps

Camera-based vehicle detection

Mobile app integration

Traffic data analytics

 Author

Your Name

Department / College Name

 License

This project is open-source and available under the MIT License.
