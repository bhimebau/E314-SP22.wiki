## Big Idea
After an introduction and a meeting with the customer in the first
week. Teams of two will be formed to work through the project. Instead
of working on a secondary project, the students will dive right into
the software prototype. They will build a fully capable battery
operated software prototype. This would include developing a kicad
schematic as the design progresses.

With a base software prototype substantially complete, the work could
transition to making a physical device. This would involve pivoting to
hardware layout and focusing on the porting of the code to the new,
more reliable platform.

Once a device is created, the device could be bench tested for power
consumption and calibrated against the SQM. At the end the students
could deploy their sensor for a 1 week trial.

## Project Phases

* Lab 0: Setup
  * Reading about the STM32 Family
  * Linux environment
  * Git/Github Setup 
  * CubeMX Setup
  * Kicad 

* P1: Software Prototype Design: Create a breadboard version of the light sensor
  * Software Tools
    * GCC
    * HAL
    * OpenOCD/GDB
  * Hardware Tools
    * Oscilloscope
    * Multimeter
  * Schematic Capture
  * Design Analysis
  * Power Measurement with ammeter
  * Topics: 
    * UART
    * Interrupts
    * Timers
    * DMA
    * Flash Programming 

* P2: Hardware Prototype Design:
  * Board Layout 
  * Target Power Measurement with STM32 Power Board
  * Enclosure Development

* P3: Testing
  * Calibration
  * Test Run Deployment
  
## Questions: 
* Does the nucleo board have a 32khz oscillator? 
* Can we adapt the nucleo board to use the LPUART rather than the UART? 
* What would be involved in measuring the core power from the nucleo power pins? 
* Could we start with FreeRTOS from CubeMX as a entry point? 
  * This might provide the advantage that things like queues and
    semaphore would be provided in a CMSIS compliant approach.
* Need to order more: 
  * L432KC Nucleo Boards
  * STM32 Power Mon
  * ST-LINK V3 Pods
  
  
  
