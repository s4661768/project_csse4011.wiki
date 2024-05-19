# Python GUI
## Configurability
The code for the GUI and its subsections uses the object oriented programing (OOP) concept to help group different features of the code together. On top of this each class is written in its own file so it is clear what parts of the code are associated with each other.

For this project the python code is broken into 5 files / classes.
1. gesture_recogniser.py -> Module containing the Gesture_Recogniser class
2. gui.py -> Module containing the GUI class
3. mqtt.py -> Module containing the MQTT class
4. thing52 -> Module containing the Thingy52_Receiver class
5. gesture.py -> Module containing the Enumerate of the types of gestures and a help function for the Enumerate

The main file (main.py) is short as its only job is to take in 1 line of user input and then initialize and start of the 4 classes (with threading where applicable).

Both of these method makes it easy for someone to add or remove features from the code without having to heavily modify other sections of the code. 

## Field Deployment
For the field deployment of the Python code I took several measures. 

The first is that I added functionality so that the user can define the COM Port and the baud rate for the DK Board connection. This functionality wasn't necessary during development as it the system was only tested on one computer but for field deployment it is necessary that the system allows the COM Port to be defined. 

Secondly there are two ways to run the code. You can start the program by running the main.py file in an IDE. You can also use my guide on creating a .bat file the run the program that way. This guide is found in the readme file in the GUI directory of the repository.

# NRF DK and Thingy:52 Boards
## Configurability
## Project Configurability
### Modular Firmware Design
Our project firmware on the Thingy:52 and nRF DK board is structured into several independent modules to enhance flexibility and ease of updating. These modules include:
- **Gesture Detection Module**: Utilizes the accelerometer sensor on the Thingy:52 to detect specific gestures for control commands.
- **iBeacon Packet Module**: Responsible for encoding the detected gestures into iBeacon packets for transmission.
- **Bluetooth Packet Module**: Responsible for decoding the iBeacon Advertising Packet to extract gesture command.
- **UART Communication Module**: Manages the data transmission between the nRF DK board and a connected Python GUI through UART.

This modular approach allows each component to be independently updated to introduce new gestures or modify transmission protocols without affecting other functionalities.

### Configuration Parameters
The system includes various user-adjustable parameters to tailor the device operation for specific use cases:
- **Gesture Sensitivity**: Users can adjust the sensitivity/threshold of the gesture detection to accommodate different operational environments or user preferences.
- **iBeacon Broadcast Interval**: The interval at which iBeacon packets are broadcasted can be modified to balance between power consumption and responsiveness.

### Use of Standard Protocols
The project leverages standard protocols, such as iBeacon for packet broadcasting and UART for serial communication. This not only ensures compatibility with a wide range of devices but also simplifies the integration of our system into existing infrastructures.

### Development and Debugging Tools
We have implemented comprehensive logging and real-time debugging tools, such as RTT, that provide visibility into system operation. These tools are crucial for quick configuration adjustments and help in diagnosing any issues during initial setup or regular operation.

## Field Deploying Plan

### Prerequisites
To ensure successful deployment and operation of our system, users are expected to have a basic understanding of Windows Subsystem for Linux (WSL) and Zephyr OS, as these are essential for managing and configuring the hardware. It is required that both WSL and Zephyr OS be pre-installed on the user's system before attempting to deploy the project.

### Hardware Preparation
Deploying the firmware on the Thingy:52 and nRF DK board involves careful preparation of the hardware. Users must ensure that both devices are equipped with a stable power supply. For our project, a continuous power source is recommended and Thingy:52 is fully charged, to guarantee uninterrupted operation.

### Pre-deployment Testing
Before deployment, it is crucial to conduct extensive testing to ensure that the communication between the Thingy:52 and the nRF DK board via iBeacon and UART is stable and reliable. This includes:
- **Testing Gesture Detection**: Verify that the accelerometer sensor on the Thingy:52 accurately detects gestures and transmits these commands effectively.
- **Testing iBeacon Packet Transmission**: Ensure that the iBeacon packets are being generated and broadcasted correctly, and that the nRF DK board can consistently receive and process these packets.
- **Testing UART Communication**: Check the stability of the UART connection with the Python GUI to ensure that data is transmitted without errors.
- **Network Reconnection Logic**: Implement and test logic to handle potential disruptions in communication gracefully, ensuring the system can recover from potential missed Bluetooth packets without manual intervention.

Monitoring tools and debug outputs via Serial or RTT can be used during this testing phase to help diagnose any issues with connectivity or data handling.

### Deployment and Installation
Once testing is completed and the system is confirmed to be stable, the devices should be deployed in a location that ensures:
- **Optimal Signal Reception**: nRF DK board should be within a suitable range to receive iBeacon transmissions without interference or missed packets.
- **Environmental Considerations**: Ensure the deployment environment does not adversely affect the hardware's operation, considering factors such as temperature, humidity, and potential physical obstructions.

### Maintenance and Firmware Updates
Regular maintenance checks are crucial to ensure the system remains operational over time. This includes:
- **Power Supply Monitoring**: Continuously check the power source to prevent any disruptions in device operation.
- **System Performance Checks**: Regularly verify system performance and the accuracy of gesture detection and data transmission.

This deployment plan is designed to ensure that non-project members can effectively deploy and maintain the system with a basic understanding of WSL and Zephyr, as these components are essential for managing and configuring the hardware.

# Turtle Bot ROS
## Configurability
## Field Deployment

# M5 Core
## Configurability
- The provided Arduino sketch demonstrates a high level of configurability, making it adaptable to various scenarios and environments. One of the primary aspects of its configurability is the use of configurable parameters for WiFi and MQTT connections. The SSID, password, MQTT server address, and topic are all defined as constants at the beginning of the sketch. This allows for easy modification without having to fully read or understand the code, enabling quick adaptation to different network environments or MQTT brokers.

- Additionally, the mapping functions offer flexibility in converting sensor values to screen coordinates. This can be particularly useful when dealing with different grid sizes or sensor ranges. The code also includes a callback function that processes incoming MQTT messages, where the deserialisation of JSON payloads allows for handling complex data structures. This function can be easily modified to accommodate additional parameters or different data formats as needed.

- The grid dimensions and cell sizes are also configurable through the constants defined at the top of the sketch, such as gridWidth, gridHeight, gridSize, and gridCellSize. This allows the user to adjust the visual representation on the display according to specific requirements. The use of predefined functions to handle WiFi setup, MQTT reconnection, and grid drawing encapsulates functionality, making the code more modular and easier to extend or modify.

## Field Deployment
- Deploying this Arduino sketch in the field involves several steps to ensure reliable operation and effective data visualization. First, it's essential to prepare the hardware, which includes the M5Core2 device and ensuring it has a stable power supply, such as a fully charged battery or a continuous power source if used in a stationary setup. For this project it should be the latter.

- Before deploying the device, it is advisable to conduct a series of tests to ensure that the MQTT connection is stable and that messages are being correctly sent and received. This includes testing the reconnection logic to handle potential network disruptions gracefully. Monitoring tools or debug output via Serial can be used during this phase to diagnose any connectivity issues.

- Once deployed, the device should be installed in a location where it can consistently receive the WiFi signal and is within the range of any sensors it may be interacting with. Regular maintenance checks should be scheduled to ensure that the device remains operational, including checking the battery life if it's not connected to a continuous power source. It is also beneficial to periodically update the firmware to incorporate any improvements or bug fixes.