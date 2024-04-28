# Bluetooth (Thingy52 to NRF_DK):
The Bluetooth communication protocol builds on the iBeacon Protocol and only the Major part of the iBeacon packet will be used. The Thingy52 will encoded drive commands in the first byte in the Major part of the iBeacon packet using the uint8_t data type. 

0 -> stop

1 -> forward

2 -> back

3 -> left 

4 -> right

The second byte of the Major and both bytes of the Minor will be set to 0xFF.

NOTE: The Bluetooth communication is only one way, Thingy52 to NRF_DK
# UART (NRF_DK to PC):
The UART communication protocol between the NRF_DK board and the PC will just consist of sending the characters '0' to '4' to the GUI according to the mapping defined in the "Bluetooth" section of this page.

NOTE: The UART communication is only one way, NRF_DK to PC
# MQTT:

For the MQTT communication the both the GUI and the Raspberry Pi will publish to the "un44779195" topic as per the guidelines in CSSE4011. The GUI publishes for the Raspberry Pi to listen and the Raspberry Pi publishes for the M5 Core to listen. 

The message will look as like this:

[ \<msg ID\> : \<msg payload\>]
### Message IDs
There are only two message IDs for this project. 'd' is to indicate the payload of the message is a drive commands and there should be disregarded by the M5 Core. 'i' indicates the message payloads contains information about the rover (position, battery life, etc.) and should be disregarded by the Raspberry Pi.
## Message Payloads
### Drive Commands
Drive command payloads should be the characters '0' to '4' as defined in the "Bluetooth" section of this page. An example message would look like
['d':'3'] for a drive command to get the rover to turn left.
### Information Packets
TO BE DEFINED BY MATTHEW AND IVAN