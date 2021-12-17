# Lab 4: Real-Time Clock 

In this lab, you will be extending your command line interface to
include commands to set the time and the date, printing the time and
date as part of the command prompt, and setting the alarm to go off
one time per minute.

## 1.0) Resources

* [Master STM32](https://leanpub.com/mastering-stm32): You should read
  chapter 18 related to the real-time clock.
* [Example Code Repository for Mastering
  STM32](https://github.com/cnoviello/mastering-stm32): Review the RTC example code posted for the l476 processor. It is located in the following directory. 

```bash
mastering-stm32/nucleo-l476RG/src/ch18
```
  This assumes that you have previously cloned this repository. 

## 2.0) Configure RTC 

Read chapter 18 of the text. Using CubeMX enable the RTC and configure
an alarm that will go off one time per minute at 30 seconds into each minute. 


## 3.0) Time/Date Set 

Create two new commands, **ts and ds**, that allow the user to set the time and the date of the system. 

* **Set date:** Commands to set the real-time clock date
  * Format: ds,*month*,*day*,*year*
  * Successful Example: Sets date to 5/31/2019. Returns OK
  ``` bash
    IULS> ds,5,31,19
    OK
    IULS>
  ```
  * Failed Example: Missing month field. Returns NOK. 
  ``` bash
    IULS> ds,5,19
    NOK
    IULS>
  ```
* **Set time:** 
  * Format: ts,*hour*,*min*,*second*
  * Successful Example: Sets time to 13:45:10 (24 hour time) - 10 seconds passed 1:45pm. Returns OK
  ``` bash
    IULS> ts,13,45,10
    OK
    IULS>
  ```
  * Failed Example: Out of range hour field. Returns NOK. 
  ``` bash
    IULS> ts,35,45,10
    NOK
    IULS>
  ```

## 4.0) Update command prompt with the current time and date

Add the time and the date to the command prompt. Your command prompt should look like the examples below. Notice that the time is updated each time the prompt is generated. 

```bash
02/07/2020 09:32:22 IULS> 
NOK
02/07/2020 09:48:52 IULS>
```


## 5.0 RTC, Blink LED 

In section 2.0, you setup an alarm to go off every minute at 30
seconds past the top of each minute. When the alarm interrupt occurs,
you should flash the LED for 100mS. You should design your solution
such that the LED code is not contained inside of the interrupt
handler. The typical approach would be to set a flag in the interrupt
handler that is then read (and reset) in the main loop.

### 6.0) What to turn in

You should commit your code to your repository and submit the link to
the repository commit. You should be prepared to demonstrate your
system's functionality in class.  This assignment is worth 100 points.





 
