# Lab2: Using CubeMX to Generate Program Templates

In this lab, you will be using ST's CubeMX program to generate a
template program for the Nucleo-L412KB board. In this template, you
will be setting up the LED and the UART. You will use this setup to
create a simple command interpreter to turn the LED on and off through
the UART.

## 1.0) Resources

* [Master STM32](https://leanpub.com/mastering-stm32): You should read
  chapter 1-4, 6, and 8. This will give you insight into the tools
  that you will be using especially
  [CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html#overview).
* [ST CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html):
* [CubeMX User's Guide](docs/CubeMX_Manual.pdf)
* [Nucleo L412KB](https://www.st.com/en/evaluation-tools/nucleo-l412kb.html)

## 2.0) Setting up your path when using SICE Linux Machines

**This section is only relevant if you are using the SICE Linux machines. If you are not go on to section 3.**

Follow the instructions located on this page to add several items
related to the class to your .bashrc file. The instructions are
located on the [Path Setup](Path_Setup) page. **Note that some of
items will become relevant later in the semester. For example, there
are items related to kicad, openscad, and cura. These are tools that
you will use to create your board and enclosure.**

## 3.0) Compiler and Debugger Setup

If you are using the SICE linux systems, the next steps will help you
setup your environment to allow the makefile to work.

The compiler that will be used this semester is the
[gcc-arm-embedded](https://launchpad.net/gcc-arm-embedded). This C
compiler is already installed on the SICE linux machines. If your path
is set correctly, you should see the following:

```bash
[bhimebau@batman:/nfs/nfs6/home/bhimebau] $ which arm-none-eabi-gcc
/l/arm2/gcc-arm-embedded/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-gcc
[bhimebau@batman:/nfs/nfs6/home/bhimebau] $
```

The debugger interface that we will be using this semester is
[openocd](https://github.com/ntfreak/openocd). This tool is also
installed on the SICE linux machines.

```bash
[bhimebau@batman:/nfs/nfs6/home/bhimebau] $ which openocd
/l/arm2/openocd/bin/openocd
[bhimebau@batman:/nfs/nfs6/home/bhimebau] $ 
```

You are encouraged to install these tools on your personal machine. We
will do our best to help you with resolving issues. However, we may
ultimately recommend that you use the SICE linux machines if the
problems absorb too much of the course staff time. 

## 4.0) Tools Installation on Ubuntu (or other Debian lineage machines)

To build and debug STM32 programs on your local Ubuntu machine, you
will need to install some tools on your VM. 

ARM has made it a bit more difficult to install the compiler in the last year of so. As a result, it is no longer possible to use the ubuntu package manager to install the compiler. To install the ARM tools, you will need to do the following: 

* [Download the binaries of the tools from ARM](https://developer.arm.com/-/media/Files/downloads/gnu-rm/10.3-2021.10/gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2)

* Unpack the tools into /usr/share

```bash
sudo tar xjf gcc-arm-none-eabi-10.3-2021.10-x86_64-linux.tar.bz2 -C /usr/share
```

* Create links to make the tools accessible across the system

```bash
sudo ln -s /usr/share/gcc-arm-none-eabi-10.3-2021.10/bin/* /usr/bin/
```

* Install additional dependencies and tools that are needed 

```bash
sudo apt install libncurses-dev libncurses5 openocd screen
```

* Once the tools have installed, you will also need to install a udev
rule. The udev system assigns permissions to USB devices at the time
that they are plugged into the machine. You will need to pull the updated course files from the upstream repository. 

```bash
git pull upstream main
```
In the **embsys_sp22** directory, copy the file **embsys_sp22/openocd/share/openocd/contrib/60-openocd.rules** file to the directory **/etc/udev/rules.d**. You will need to do this copy using **sudo**. 

To bring these rules into effect, you will need to restart udev. 

```bash
sudo service udev restart
```

## 5.0) CubeMX Installation

You can install CubeMX on your personal machine or on the SICE linux
machines. If you decide to do the installation on the SICE linux
machines, it is recommended that you direct the installation into your
nobackup space. This will prevent you from exceeding your home
directory quota. The space that you are allocated in your nobackup
area has a much larger quota but it is not backed up - hence the
name:). This is a reference to a page on how to create a nobackup
space: [SICE Data
Storage](https://uisapp2.iu.edu/confluence-prd/pages/viewpage.action?pageId=123962107)

To keep the size of the CubeMX package reasonable, it does not include
the libraries the processor families. You will need to install these
from inside of CubeMX.  Go to the section of CubeMX entited: *Install
or remove embedded software packages* and install the **L4 Family**
libraries. These will be needed for the board that we will be
using. **You should change the location where Cube puts this library
in the Help->Updater Settings. You need to make sure that this
location is in your nobackup space. Failing to do this may lead to
issues with exceeding your storage quota.**


## 6.0) Creating a Project for the Nucleo-L412KB

Use the **Board Selector** to create a new project for the
**Nucleu-L412KB**. From the project manager, setup the directories to
point to the correct location inside of your repository. Set the
toolchain/IDE dialog to generate a Makefile project. Then generate the
code.

This will create a sequence of directories that include a makefile to
build the project. You will need to make sure that you path
environment variable points to the linux tools at /l/arm2/isetools if
you are running on the SICE linux machines. If you are on your
personal machine, you will need to make sure that the Makefile can
find the arm-none-eabi tools.

```bash
<<<<<<< HEAD
[bhimebau@batman:/nfs/nfs6/home/bhimebau/scratch/l412_test] $ ls
Drivers  Inc  l412_test.ioc  Makefile  Src  startup_stm32l412xx.s  STM32L412KBUx_FLASH.ld
[bhimebau@batman:/nfs/nfs6/home/bhimebau/scratch/l412_test] $
```

Typing ***make** to build the project. This will generate compiler output for each file that is built. The output will look like the following (abreviated to keep the length reasonable): 

```bash
[bhimebau@batman:/nfs/nfs6/home/bhimebau/scratch/l412_test] $ make
mkdir build
arm-none-eabi-gcc -c -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard -DUSE_HAL_DRIVER -DSTM32L412xx -IInc -IDrivers/STM32L4xx_HAL_Driver/Inc -IDrivers/STM32L4xx_HAL_Driver/Inc/Legacy -IDrivers/CMSIS/Device/ST/STM32L4xx/Include -IDrivers/CMSIS/Include -IDrivers/CMSIS/Include -Og -Wall -fdata-sections -ffunction-sections -g -gdwarf-2 -MMD -MP -MF"build/main.d" -Wa,-a,-ad,-alms=build/main.lst Src/main.c -o build/main.o
...
...
...
arm-none-eabi-gcc build/main.o build/stm32l4xx_it.o build/stm32l4xx_hal_msp.o build/stm32l4xx_hal_tim.o build/stm32l4xx_hal_tim_ex.o build/stm32l4xx_hal_uart.o build/stm32l4xx_hal_uart_ex.o build/stm32l4xx_hal.o build/stm32l4xx_hal_i2c.o build/stm32l4xx_hal_i2c_ex.o build/stm32l4xx_hal_rcc.o build/stm32l4xx_hal_rcc_ex.o build/stm32l4xx_hal_flash.o build/stm32l4xx_hal_flash_ex.o build/stm32l4xx_hal_flash_ramfunc.o build/stm32l4xx_hal_gpio.o build/stm32l4xx_hal_dma.o build/stm32l4xx_hal_dma_ex.o build/stm32l4xx_hal_pwr.o build/stm32l4xx_hal_pwr_ex.o build/stm32l4xx_hal_cortex.o build/stm32l4xx_hal_exti.o build/system_stm32l4xx.o build/startup_stm32l412xx.o -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard -specs=nano.specs -TSTM32L412KBUx_FLASH.ld  -lc -lm -lnosys  -Wl,-Map=build/l412_test.map,--cref -Wl,--gc-sections -o build/l412_test.elf
arm-none-eabi-size build/l412_test.elf
   text    data     bss     dec     hex filename
   7968      32    1696    9696    25e0 build/l412_test.elf
arm-none-eabi-objcopy -O ihex build/l412_test.elf build/l412_test.hex
arm-none-eabi-objcopy -O binary -S build/l412_test.elf build/l412_test.bin
[bhimebau@batman:/nfs/nfs6/home/bhimebau/scratch/l412_test] $
```
You should note that you now have a build directory. This directory will look like the following: 

```bash
[bhimebau@batman:/nfs/nfs6/home/bhimebau/scratch/l412_test/build] $ ls
l412_test.bin             stm32l4xx_hal_dma_ex.lst         stm32l4xx_hal_flash_ramfunc.o  stm32l4xx_hal_pwr.d       stm32l4xx_hal_tim_ex.o
l412_test.elf             stm32l4xx_hal_dma_ex.o           stm32l4xx_hal_gpio.d           stm32l4xx_hal_pwr_ex.d    stm32l4xx_hal_tim.lst
l412_test.hex             stm32l4xx_hal_dma.lst            stm32l4xx_hal_gpio.lst         stm32l4xx_hal_pwr_ex.lst  stm32l4xx_hal_tim.o
l412_test.map             stm32l4xx_hal_dma.o              stm32l4xx_hal_gpio.o           stm32l4xx_hal_pwr_ex.o    stm32l4xx_hal_uart.d
main.d                    stm32l4xx_hal_exti.d             stm32l4xx_hal_i2c.d            stm32l4xx_hal_pwr.lst     stm32l4xx_hal_uart_ex.d
main.lst                  stm32l4xx_hal_exti.lst           stm32l4xx_hal_i2c_ex.d         stm32l4xx_hal_pwr.o       stm32l4xx_hal_uart_ex.lst
main.o                    stm32l4xx_hal_exti.o             stm32l4xx_hal_i2c_ex.lst       stm32l4xx_hal_rcc.d       stm32l4xx_hal_uart_ex.o
startup_stm32l412xx.d     stm32l4xx_hal_flash.d            stm32l4xx_hal_i2c_ex.o         stm32l4xx_hal_rcc_ex.d    stm32l4xx_hal_uart.lst
startup_stm32l412xx.o     stm32l4xx_hal_flash_ex.d         stm32l4xx_hal_i2c.lst          stm32l4xx_hal_rcc_ex.lst  stm32l4xx_hal_uart.o
stm32l4xx_hal_cortex.d    stm32l4xx_hal_flash_ex.lst       stm32l4xx_hal_i2c.o            stm32l4xx_hal_rcc_ex.o    stm32l4xx_it.d
stm32l4xx_hal_cortex.lst  stm32l4xx_hal_flash_ex.o         stm32l4xx_hal.lst              stm32l4xx_hal_rcc.lst     stm32l4xx_it.lst
stm32l4xx_hal_cortex.o    stm32l4xx_hal_flash.lst          stm32l4xx_hal_msp.d            stm32l4xx_hal_rcc.o       stm32l4xx_it.o
stm32l4xx_hal.d           stm32l4xx_hal_flash.o            stm32l4xx_hal_msp.lst          stm32l4xx_hal_tim.d       system_stm32l4xx.d
stm32l4xx_hal_dma.d       stm32l4xx_hal_flash_ramfunc.d    stm32l4xx_hal_msp.o            stm32l4xx_hal_tim_ex.d    system_stm32l4xx.lst
stm32l4xx_hal_dma_ex.d    stm32l4xx_hal_flash_ramfunc.lst  stm32l4xx_hal.o                stm32l4xx_hal_tim_ex.lst  system_stm32l4xx.o
[bhimebau@batman:/nfs/nfs6/home/bhimebau/scratch/l412_test/build] $ 
```
The two files that are important are the **bin** and the **elf**
file. The **bin** file can be dragged into the folder that is created
when the nucleo board is connected. The **elf** file contains
debugging information that we will use when we are doing gdb
debugging.

For now, you should use the file browser to drag and drop your bin
files into the device exposed by the nucleo board.


## 7.0) Building an Application

Modify your **main.c** project file (in the Src directory) to allow
you to turn the LED on/off from the serial port. The serial port
should be set up as 9600 Baud with 8-N-1 parameters. The commands that
should be accepted are:

* **LON**: Turn the LED on. 
* **LOF**: Turn the LED off. 

**Make sure that you only modify the template in the sections
designated for modification. This will allow you to modify the
template from CubeMX and re-generate the code without disturbing your
changes.**

**Note** You should pay special attention to the section 8.6 of the
course text. This section explains how to retarget the serial
I/O. This will allow important C library functions such as printf and
scanf to locate the appropriate I/O devices.

You will be using an application called **screen** to communicate with
the serial port on the Nucleo Board. When the nucleo is plugged in, a
device named **/dev/ttyACMx** is created. Typically the **x** will be
**0**. 

You will be opening the **/dev/ttyACM0** device with the utility
[screen](https://gist.github.com/jctosta/af918e1618682638aa82). The
above link take you to a cheat sheet for the key bindings on
screen. The most important binding is the one used to exit: **ctrl-a
k**. You will run screen as follows:

```bash
[bhimebau@batman:/nfs/nfs6/home/bhimebau] $ screen /dev/ttyACM0 9600
```

Note that the arguments to screen are the specific device (ttyACM0)
and the serial baud rate (9600). The baud rate must match the
configured baud rate of the STM32.


### 8.0) What to turn in

You should commit your code to your repository and submit the link to
the repository commit. This commit should include the LON/LOF
commands. This assignment is worth 100 points.





 
