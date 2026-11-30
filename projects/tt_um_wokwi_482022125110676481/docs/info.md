<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
Change the dip switch that represents bits 0-4 to represent the respective ASCI code for the capital Alphabets that you want to send, then turn on TX and Enable pins


## How to test

Example Sending 'A'

Set the Arduino serial baud rate Serial.begin(<baud rate>); in the *.ino file to 300
Set the Wokwi clock frequency "attrs": { "frequency": "300" } in the diagram.json to 300 as well
Set SW7 to OFF ("Load")
Set SW2 to ON and SW3-6 to OFF
Set SW7 to ON ("TX")
Set SW8 to ON ("Output Enable")

## External hardware

An MCU for testing
8 Dip switch
