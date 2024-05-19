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

Secondly there are two ways to run the code. You can start the program by running the main.py file in an IDE. You can also use my guide on creating a .bat file the run the program that way.
# NRF DK and Thing52 Boards
## Configurability
## Field Deployment

# Turtle Bot ROS
## Configurability
## Field Deployment

# M5 Core
## Configurability
## Field Deployment