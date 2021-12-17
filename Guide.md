## Class Breakdown 

## Project Development: 

* Introduction
  * 1a: Class/Project Introduction, Tools Overview 
  * 1b: Meeting with the Customer 
  * Assignment: Setup Team Github Repository, read git book chapters 1-3. 
* Tools Introduction 
  * 2a: PCB Design Process
  * 2b: Kicad Schematic 
  * Assignment: Kicad Tutorial
* Microcontroller Introduction
  * 3a: Arm Cortex (p1-20)
  * 3b: STM32 Family (p24-47) 
  * Assignment: Read (p53-96), Install CubeMX, Create a basic project. 
* Debugging/Downloading/GPIO 
  * 4a: OpenOCD/GDB (p147-176) 
  * 4b: GPIO (p178-192), Input: Switch Debouncing,  Output: Led Current Output, Oscilloscope 
  * Assignment: Create a project with 2 buttons and 3 Leds. The design
    should count up/down based on which button is pressed. The counter
    will be 0-7 and wrap. Should turn in kicad schematic and cubeMX project.
* Interrupts: 
  * 5a: Interrupts/NVIC 
  * 5b: Systick/External Interrupts
  * Assignment: Redesign the button project to use the systick interrupt for timing and external interrupts for the buttons. 
* UART Communication: 
   * 6a: UART Overview (p226-259)
  * 6b: UART Driver Design, Protocol Analyzer 
  * Assignment: Modify the button project to include a serial terminal interface. 
* PCB Design
  * 7a: Kicad PCBnew, Battery Systems
  * 7b: Exam 1 
  * Assignment: Design a board including a battery, power board connector, STM32L432, LED, Button, JTAG SWD Connector, and Pins for UART Connection. Create a Bill of Materials for your design. 
* I2C Communication
  * 8a: I2C Overview (p434-464)
  * 8b: I2C Driver Development 
  * Assignment: Write a program to collect temperature and light data with the STM32L432. Add the sensor to the schematic and the to the PCB Design. 
* Real-Time Clock 
  * 9a: Real-Time Clock Overview (p495-509)
  * 9b: Real-Time Clock Driver Development 
  * Assignment: Create a program that writes temperature and light data to the STM32L432 SRAM every minute. Add UART commands to read the data from the SRAM. Add a temperature compensated crystal for the RTC to your PCB. Order your board from a PCB house. 

## Project Construction (post-spring break):

* Flash Memory Storage 
  * 10a: Memory Layout Overview (p543-583)
  * 10b: Flash Memory Management (p584-608) 
  * Assignment: Modify your STM32 code to write the temperature and
    light data to Flash. Board should be capable of being powered off
    and restarting without corrupting current location in Flash. Update UART commands to dump the data using a python script. 

* Prototype Construction 
  * 11a: Soldering Technique, New board build session
  * 11b: Exam 2 
  * Assignment: Port your code to run on your new board. Demonstrate
    that your new board matches the specified functionality of the system developed in assignment 10. 
    10-Assignment.

* Power Management
  * 12a: Power Management Overview (p511-542)
  * 12b: ST Power Monitoring Board 
  * Assignment: Integrate power management into your design to get the system power consumption average below 10uA. 

* Enclosure Design
  * 13a: OpenScad Introduction 
  * 13b: Enclosure Design and printing session. 
  * Assignment: Design an enclosure to mount to PVC pipe. Your design should include a clear plexiglass lid to allow the light sensor to view the sky. 

* Deployment Issues
  * Watchdog Timer Overview (p487-495): Unwedge a system that get stuck. 
  * Booting Process (p608-635): Utilizing the integrated bootloader to update processor firmware. 
  * Assignment: Deploy your light sensor outside of Luddy hall for 5 days. 

* Project Presentations
  * Internal Presentations
  * Presentation to HNF

9 weeks before spring break
6 weeks after spring break 
15 weeks total

30 sessions
2 sessions for exams. 

28 sessions total 

## Class Tools: 
* Some linux based editor
* gcc
* Openocd/gdb
* git 
* Oscilloscope
* Protocol Analyzer
* Kicad
* Openscad


## Actions: 
* Contact Andrea/Others at HNF about project meeting. 
