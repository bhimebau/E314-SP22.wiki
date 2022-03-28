# Lab 10: Power Estimation and Prototype Cost Estimation

## 1.0) Overview

In this lab, you will be designing the power management strategy of your system. You will be utilizing CubeMX to complete this section. 


## 2.0) References

* [CubeMX Manual](docs/CubeMX_Manual.pdf): Section 5.1 is includes the
  relevant information related to the power consumption calculator.
  
* [MacroFab Documentation](https://macrofab.com/knowledgebase/?_ga=2.95626076.1703488417.1586288290-624064378.1586288290): You should watch the videos in the "Macrofab Platform Help" section. 

* [Shapeways](https://www.shapeways.com/create): Online 3D printing service documents

* [Sculpteo](https://www.sculpteo.com/en/?gclid=Cj0KCQjwm9D0BRCMARIsAIfvfIbiZfIoNsUYYrVYrXYGArgpxTXgruab46SzmuHltwWjeCYT8hVQXpUaAsF7EALw_wcB): Online laser cutting service. 

## 3.0) Power Management Design 

In this section, you will be leveraging the CubeMX power consumption
calculator to estimate the system battery life. You should assume that
that the system takes light samples every 15 minutes, 12 hours a
day. A sample take a maximum of 15 seconds. 

You should consider the following: 
* Running Modes:
  * RUN (Range 1)
  * RUN (Range 2) 
  * LPRUN 
* Low Power Modes:
  * SLEEP
  * LPSLEEP
  * STOP 0
  * STOP 1
  * STOP 2
  * STANDBY + 32KB
  * STANDBY

You should create an analysis document that includes the following: 

* Background: Discussion about the system and what is included in your
  power measurements. You should include not only the processor in
  your analysis but also the light sensor. You can get it's current
  consumption from the datasheet.
* Analysis of all running modes and low power modes (include plots
  from the power consumption calculator and discussion describing each
  plot)
* Conclusion: Make an argument for the best power management strategy. 

Your report can be written with any tool that you prefer. However, you
should submit a pdf.

## 4.0) Macrofab/Shapeways Build Cost Estimation 

In this section, you are going to develop a prototype cost estimate
for your system. You will be estimating the cost to build the
following quantities of systems:

* 5
* 20
* 50
* 100 

You will assume that final assembly and programming will be done by
you. This cost does not need to be accounted for in the cost
estimate. You should create an analysis document that includes the
following information:

* Background: Brief discussion about the design including renderings
  of the board, 3D printed enclosure, and laser cut lid.
* Analysis of the cost data for the populated board, 3D enclosure, and
  laser cut lid. You should create accounts at Macrofab, Shapeways,
  and Sculpteo to use each of their quoting services. You should quote
  the cost for the quantities listed above.
* Conclusion: Based on the prototype cost, what recommendation can you
  make regarding making the prototyping cost as low as possible.

Your report can be written with any tool that you prefer. However, you
should submit a pdf.

## 5.0) What to turn in

Create a folder named Lab10 in your repository. Include the following
documents in that folder.

* Power Analysis Report in pdf format (50 pts)
* Prototype Cost Analysis in pdf format (50 pts)









 
