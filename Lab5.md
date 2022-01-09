# Lab 5: Reading Sensors 

In this lab, you will be adding commmands to enable the measurement of
the TSL237 light sensor, the ambient temperature, and the battery
voltage.


## 1.0) Resources

* [Master STM32](https://leanpub.com/mastering-stm32): You should read
  chapter 11 (Timers) and chapter 12 (A2D). 
* [Example Code Repository for Mastering
  STM32](https://github.com/cnoviello/mastering-stm32): Review the
  timer capture example (chapter 11, example 6) code posted for the
  l476 processor. Additionally, you should review the approach to read
  from the internal temperature (chapter 12, example 1).

```bash
mastering-stm32/nucleo-l476RG/src/ch11
mastering-stm32/nucleo-l476RG/src/ch12
```
This assumes that you have previously cloned this repository. 

* [TSL237 Datasheet](docs/TSL237_DS000156_3-00.pdf): Review the datasheet to ensure that you understand the signal from the light sensor. 

## 2.0) TSL237 Light Sensor

In this section, you will be using the Timer 2 (channel 1) capture
input located on pin PA5 to measure the period of the signal coming
from the light sensor. You should review the TSL237 datasheet to
connect the sensor to your nucleo board. 

![TSL237 Connections](images/lightsensor_connections.png)

Verify that the sensor is functioning (sensitive to changes in light)
with an oscilloscope.

![TSL237 Scope](images/scope_trace.bmp)

Create a command that prints the frequency of the light sensor signal. The command will look like the following: 

```bash
IULS> tsl237
4537.10 hz
OK
```

## 3.0) Temperature

Create a command that reads the internal processor temperature. This cab be accomplished by reading the **ADC_CHANNEL_VREFINT** channel. The temperature command should have the following format: 

```bash
IULS> temp
24 C
OK
```

## 4.0) Battery Voltage

Use the internal reference voltage to read system external voltage. This can be accomplished by reading the **ADC_CHANNEL_VREFINT** channel. The battery command should have the following format: 
```bash
IULS> battery
3.29 V
OK
```

## 5.0) ADC Calibration

At the ST factory, calibration values are stored in flash that allow the ADC to be more accurate. When you initialize the ADC, you should run this calibration. Below is an example: 

```c
  HAL_ADC_Init(&hadc1); // Inialize the A2D
  while (HAL_ADCEx_Calibration_Start(&hadc1,ADC_SINGLE_ENDED) != HAL_OK);   // Calibrate the A2D

```

### 6.0) What to turn in

You should commit your code to your repository and submit the link to
the repository commit. You should be prepared to demonstrate your
system's functionality in class.  This assignment is worth 100 points.





 
