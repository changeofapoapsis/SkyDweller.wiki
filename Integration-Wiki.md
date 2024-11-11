Welcome to the SkyDweller wiki!

Wiki: Integrating Ultrasonic Sensor Example Code with Real Sensor Platform

This guide walks you through connecting a real ultrasonic sensor to the DJI Payload SDK example code provided in this repository. For demonstration purposes, we’ll use the MaxBotix MB1240 XL-MaxSonar-EZ4 as an example sensor, but the steps are similar for other ultrasonic sensors with UART or PWM interfaces.

1. Hardware Setup
Components Needed

DJI-Compatible Drone (e.g., DJI Matrice series) with payload capabilities
MaxBotix MB1240 XL-MaxSonar-EZ4 Ultrasonic Sensor (or similar sensor with UART or PWM output)
Microcontroller (e.g., Arduino or STM32 if UART direct connection isn’t possible)
Wires and Connectors
Wiring the Sensor

The MaxBotix MB1240 provides three output modes (UART, PWM, and analog). For this example, we’ll use UART output, which is compatible with the DJI PSDK’s data transfer capabilities.

Power Connection: Connect the MaxBotix sensor’s +5V pin to a 5V power supply and GND to ground.
Data Connection:
Connect the sensor’s TX pin to the DJI payload’s UART RX pin.
If the DJI payload does not support UART directly, connect the sensor’s TX pin to a microcontroller, which can then forward data to the DJI payload.
2. Software Setup
Step 1: Modify the Example Code

In the example code, we’ll add actual data acquisition code for the MaxBotix sensor. This involves updating read_ultrasonic_example.cpp to handle data from the sensor.

Clone the Repository:
git clone https://github.com/your-username/dji-psdk-integration.git
cd dji-psdk-integration

Open read_ultrasonic_example.cpp and update the readUltrasonicSensor() function:
// Updated function to read data from MaxBotix MB1240 over UART

float readUltrasonicSensor() {
    int serialData;
    float distance;

    // Read UART data from the MaxBotix sensor
    if (Serial.available() > 0) {
        serialData = Serial.read();
        distance = serialData * 1.27; // Example conversion factor to cm
        return distance;
    }

    // Return -1 if no data is read
    return -1;
}

Note: Modify the Serial.read() method if using a specific UART library for DJI or the microcontroller.
Step 2: Compile and Build

Compile the example code with the updated sensor read function:

mkdir build && cd build
cmake ..
make
After building, the code should be ready to run and interact with the ultrasonic sensor.

**Running and Testing the Integration**
Step 1: Upload or Execute the Code

Upload to Microcontroller (if using a microcontroller like Arduino).
If the sensor is connected directly to the DJI payload, run the compiled code directly on the payload hardware.
Run the Example Program:
./build/read_ultrasonic_example
Step 2: Monitor Data Output

View Console Output: The program will print distance data readings to the console if the sensor is connected and transmitting data correctly.
Sample output:

Ultrasonic sensor distance: 120.45 cm
Ultrasonic sensor distance: 119.80 cm

**Troubleshooting**:
No data output: Check sensor wiring and ensure the correct UART pins are connected.
Incorrect readings: Verify conversion factors for your specific sensor and consult the sensor’s datasheet for adjustments.
4. Sending Data to the Drone
To send sensor data to the DJI drone, ensure the send_ultrasonic_data_example.cpp file is configured correctly. Test by running the code to observe data flow from the payload to the drone.

**Additional Resources**

MaxBotix MB1240 Datasheet
DJI Payload SDK Documentation: https://developer.dji.com/payload-sdk/

UART Serial Communication with DJI PSDK: Refer to DJI’s documentation for handling UART communication with payload devices.

With this setup, you should have a fully integrated ultrasonic sensor with the DJI payload, providing real-time distance data to the drone.