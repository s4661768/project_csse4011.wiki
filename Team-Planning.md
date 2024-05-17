MATT:
- ROS

IVAN:
- M5 Core
- ROS with Matt (nvm not needed lol)

CONNOR:
- Kinect Interfacing

NATHAN:
- Kinect Interfacing


System Arch:
- Laptop as hub (running python [I think])
- Kinect connects to laptop
- Bot recvs ROS msgs
	- M5 Core recv MQTT (Display location)


TBC:
- Who sends MQTT msgs to M5 Core
- How the Kinect is 


___________________________________________________
# 28/4 
_____________________________________
## Changes to project:

### Thingy as secondary controller:
- Takes accelerometry info and send over Bluetooth to DK board
- DK recvs Bluetooth and sends a drive message over serial to python GUI
- Python sends drive msg over MQTT to Matt's RPi
- using iBeacon Protocol
	
Notes:
- Needs a calibration mode

### Webcam Gesture Controller as primary controller:
- The current hand recognition will be used as the primary gesture controller
- Recognise different fingers and send drive msgs to RPi over MQTT

Notes:
- Need to define control gestures (finger x means forward, etc.)

### GUI (python):
- Has button to toggle between primary and secondary controller

___________________________________________________
## For Milestone:
- Nathan:
	- Wireless Network Communications
	- Wiki
- Matt:
	- Project Sys Overview
	- System Int
	- KPIs

___________________________________________________
## For Final Submission:
- Nathan:
	- Project Configurability and Field Deploying Plan (Discussed or shown) [For Python and Zephyr]
- Matt:
	- Localization
        - Project Configurability and Field Deploying Plan (Discussed or shown)[For ROS]
- Connor:
        - Poster
- Ivan:
        - Project Configurability and Field Deploying Plan (Discussed or shown) [For M5]
