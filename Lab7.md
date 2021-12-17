# Lab7: System Schematic Design 

## 1.0) Overview

In this lab, you will design the schematic for the system. You are
encouraged to follow the provided reference design as you develop your
solution. However, you are allowed to deviate from this design
assuming that you understand the implications of the difference.

This lab assumes that you have worked through the [kicad
tutorial](https://docs.kicad-pcb.org/master/en/getting_started_in_kicad/getting_started_in_kicad.pdf). Additionally,
you should pull from the course repository. There is an included
symbol library and package library that includes the parts that are
not in the standard libraries for kicad. These parts are in the
**kicad/parts/** directory. You should make sure to add this directory
to both the symbol libraries and the package libraries.

If you are working on the SICE linux machines in the lab, you will
want to set up the standard libraries that are associated with
kicad. The following is a tutorial for setting up these libraries:
[Kicad_Lib](Kicad_lib).

## 2.0) Reference Design

A reference schematic has been included that demonstrates an approach
to the design of the light sensor. You are free to change this
schematic as needed. 

![Full Schematic](images/board_full.PNG)

### 2.1) Processor Core

This design will use the STM32L432KC. You will note that connections
to the pins are done with labels. These work like global
variables. You will find a matching label somewhere else in the
schematic. These two pins will be connected with a wire. This is done
to keep the schematic from being too cluttered.

You will also notice two capacitors. These capacitors are what is
known as **decoupling capacitors**. They serve the same function that
a water tower serves in a municipal water system. They provide quick
access to energy when it is demanded. This is similar to the surge demand on
the water system when many people wake up and take a shower at the
same time. 

The capacitor charges from the power system of the board in the times
between processor switching events. When the processor switches, the
instantaneous demand for current is serviced from the capacitor. You
have two values because there are the typical switching events that
occur on every clock cycle. These are served by the smaller cap. The
larger cap is there to service the higher load but less frequent
switching events such as a GPIO pin changing state.

You will also notice a little circle labeled **TP**. This is a test
point. The purpose of this is to make it possible to probe this
particular pin with an oscilloscope or an automated testing system in
a production environment. The specific purpose of this particular test
point is to enable the measurement of the internal processor clock on
the STM32.

![Processor Core](images/processor.PNG)

### 2.2) Debug Interface

The board interface is a specific 14-pin Samtec Connector. Samtec is a
connector company in Louisville, KY. You can find details about the
connector at
[Digikey](https://www.digikey.com/products/en/connectors-interconnects/rectangular-connectors-headers-male-pins/314?k=FTSH-107-01-L-DV-K&k=&pkeyword=FTSH-107-01-L-DV-K&sv=0&pv7=2&sf=0&quantity=&ColumnSort=0&page=1&pageSize=25). This
connector will allow you to attach the debugger pod. We will be using
the [STLINK-V3
Pod](https://www.st.com/en/development-tools/stlink-v3set.html).

![Debug Interface](images/debug.PNG)

### 2.3) 32.768Khz Oscillator 

To keep accurate time across a wide range of temperatures, the clock
reference used by the RTC needs to be selected very carefully. The
[Epson
TG-3541](https://www5.epsondevice.com/en/products/crystal_oscillator/tg3541ce.html)
is accurate across a broad range of temperatures. You should note that
the light sensor can see temperatures in the range of -40 to 100C.

The nominal frequency the crystal is 32.768khz. The XB version of this
crystal has an accuracy of +/- 5ppm from -40-85C. The accuracy gets
worse at high temperatures +/- 8ppm from 85-105C. This means that
the RTC oscillator frequency will vary between the following
frequencies.

* Low: 32.768khz * (1 - 8e-6) = 32.7677khz
* High: 32.768khz * (1 + 8e-6) = 32.7683khz

There are 2.592e6 seconds in a month (60 * 60 * 24 * 30 = 2.592e6
seconds ) The implication of an 8 ppm error is that the time can vary
in the following way:

* 2.592e6 - (2.592e6 * (1 - 8e-6)) = **20.7360 seconds**

We can expect the time to vary by +/- 21 seconds/month. This is an
error that is very difficult to correct (correction requires
frequently recording the temperature to remove the partial errors that
sum to the total error). This time error means that the data
timestamps are no more than this accurate. Given an hourly sampling,
this might be fine at 1 month from the setting of the time. However,
this would become +/-5 minutes at one year from setting the
clock. This needs to be taken into consideration when deciding on how
often the data must be collected from the device where the time would
presumably be reset to the actual time.

![32.768 Oscillator](images/osc.PNG)

### 2.4) Board Power

Your board will be powered from an [Energizer CR2032
Battery](https://data.energizer.com/pdfs/cr2032.pdf). This is a coin
cell battery without leads. You will be using a [battery
holder](https://www.digikey.com/products/en?keywords=36-1060CT-ND) to
allow the battery to be easily swapped.

From analyzing the data sheet for the Energizer CR2032, you may notice
that the temperature range for this battery is -30-60C. This does not
account for the extremes that the Hoosier National Forest experiences
across a full year. However, the battery is adequate for May
temperatures. Additionally, these batteries are much more cost
effective than a battery that can handle the full range of temperature
extremes. This is why this battery is the best choice for this portion of the development cycle. 

You will also notice two additional components. The first is a 4 pin
connector. This component enables the connection of the [STM32 Power
Shield](https://www.st.com/en/evaluation-tools/x-nucleo-lpm01a.html). We
will be using this board in place of the battery. This board is
essentially a precision power supply with the capability to
dynamically measure the current delivered. This allow the developer to
watch the current consumption of specific modes of system operation.

The jumper is a component that is actually just 3 pieces of copper
very closer together on the board. It will allow you to create a
solder bride to select either the power monitor (most of development
cycle) and the battery (deployment of the system in the field).

![Power Input](images/power.PNG)

### 2.5) Light Sensor

The [TSL237S light sensor](docs/TSL237_DS000156_3-00.pdf) is the same
 component that is used in the [Unihedron Sky Quality
 Meter](http://unihedron.com/projects/darksky/). The SQM is the only
 currently qualified device allowed for [IDA
 designation](https://www.darksky.org/wp-content/uploads/2018/12/IDSP-Guidelines-2018.pdf)
 at this point. The goal for this device to also be qualified. Using
 the same sensor will make the case for this sensor easier to make.

From looking at the TSL327 datasheet, you may notice that this sensor
draws approximately 2mA when operational. The target for our sensor is
to have an average current draw that is less than 10uA. The
implication of this difference is that the light sensor cannot be
continuously powered. As such, you will notice the signal
**sensor_pwr** connected to the VDD pin of the sensor. This signal is
coming from a GPIO pin on the processor. This will allow the power to
the sensor to be cut when not specifically taking a measurements (12
times daily).

![Light Sensor](images/light_sensor.PNG)

### 2.6) UART Connector

One feature of the STM32L4 series of processors is what is known as the
LPUART. LP stands for low power. This feature allows the LPUART to be
clocked from the RTC oscillator and run while the other parts of the
processor are stopped to save power. The implication of this feature
is that the LPUART can receive characters even with the processor is
not operating. Once a character is received, the processor can be
woken up to handle it and then allowed to go back to being
stopped. Once a complete message is received (newline, etc), the
processor can go ahead and do the work associated with the
command. This approach allows the processor to maximize it's time in
stop mode.

A 3-pin connector is added to your board to facilitate connection with
a USB-Serial converter. You will notice that there are two resistors
between the connector pins and the processor. These resistors limit the
current that can flow when two systems with different voltages
(USB-Serial Converter and sensor board in this case) are connected to
together.

![UART](images/uart.PNG)

### 2.7) Mounting Holes

Depending on your enclosure design, you will likely need some type of
mounting holes to fix the board into the enclosure. However, you might
decide to use less than 4 holes.

![Mounting Holes ](images/mounting.PNG)


## 3.0) Preparing Design for the Layout Process

In this section you will be going through the processes that prepare
the design for work in the kicad layout tool. The final step will be
to create a netlist. The netlist is a text document generated by the
the schematic tool and read by the layout tool. This document
communicates the packages used in the design and their connections.

### 3.1) Schematic Annotation

Annotating the schematic means assigning unique reference designators
to each of the components in the schematic. Review the [kicad
tutorial](https://docs.kicad-pcb.org/master/en/getting_started_in_kicad/getting_started_in_kicad.pdf)
to refresh your memory on how to do this operation.

### 3.2) Error Checking

You need to perform error checking on your schematic. You should
investigate any warnings or errors to make sure that you understand
the nature of the issue.


### 3.3) Assigning Packages 

This is the part of the process where a package is assigned to each
schematic symbol. When you have finished, the list should look like
the following:

![CVPCB](images/association.PNG)

### 3.4) Netlist Generation

Use the netlist generation tool in the schematic capture tool to
create a netlist. This file will be read by the pcb layout tool.

## 4.0) Layout Tool

Start the layout tool. In the layout tool, import the netlist. This
will give you a collection of parts that are ready to place and
connect with wires. The next lab will focus on connecting these parts. 

![pcbnew](images/pcb.PNG)

## 5.0) Bill-Of-Materials

In this section, you will be creating a bill-of-materials (BOM) for
the design. You should investigate how to accomplish this task through
Kicad. It is also ok if you just want to do this task manually.

Regardless of the initial generation of the list of components, you
should create an Excel file (xlsx) that includes the following
information:

* Component Manufacturer's Part Number
* Component Description
* Reference Designator(s)
* Distributor (Mouser, Digikey)
* Unit Cost (Price based on 1000 light sensors being created)
* Extended Cost (If there are more than 1 of the component on the
  board, this would be the unit cost multiplied by the number of
  parts).
* Link to the Distributors page for the component

## 6.0) Design Analysis

In system design, it is important to understand that there are very
often many ways to accomplish a given design. In this section, you
will be considering alternate components for the design's processor.

Propose 3 viable alternatives to the STM32L432KC. Discuss the
advantages and disadvantages of each option. Highlight you
recommendation for the best option and provide justification for why
this is the best choice. The following is a list of potential
dimensions of analysis. There are many others and you are not required
to use all of these dimensions.

* package size
* cost
* memory size
* peripherals
* power utilization
* vendor (others vendors might include NXP, TI, etc.). 

You document should include the following sections: 

* Executive Summary (1 or 2 paragraphs)
* Discussion of the alternatives
* Recommendation

You should produce a pdf with your analysis. There is not a fixed page
limit. However, it is unlikely that a complete analysis will take less
than 2 pages. If the document is more than 5 pages, it is likely that
the analysis is not concise enough.

## 5.0) What to turn in

You should create a folder named **Lab7** in your course repository with the
following documents. **Note that all of the documents need to be in
pdf format to receive full credit**

* (30 pts) pdf of your schematic (**do not include the kicad file here**)
* (30 pts) pdf of the bill-of-materials
* (40 pts) pdf of the design analysis 






 
