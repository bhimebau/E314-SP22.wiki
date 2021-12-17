## Guide for Setting Up Embedded Systems Linux Environment 

You should add the following to your .bashrc file in your SICE linux
home directory. This will set up environment variables, additions to
PATH, and aliases to allow you to run the tools for the class.

In some of the lines below, there are references to **nobackup**. This
presumes that you have run the installer for the specific application
and done the install in the listed **nobackup** directory.

```bash 
module load emacs/26.1
module load git/2.4.6
module load kicad/5.1.5
module load gcc
export KICAD_SYMBOL_DIR=~/nobackup/kicad/kicad-symbols
export KICAD_TEMPLATE_DIR=~/nobackup/kicad/kicad-templates
export KICAD_USER_TEMPLATE_DIR=~/nobackup/kicad/user-templates
export KIGITHUB=https://github.com/KiCad
export KISYS3DMOD=~/nobackup/kicad/kicad-packages3
export KISYSMOD=~/nobackup/kicad/kicad-footprints
export PATH=/l/arm2/jre1.8.0_211/bin:$PATH
export PATH=/l/arm2/openocd/bin:$PATH
export PATH=/l/arm2/gcc-arm-embedded/gcc-arm-none-eabi-9-2019-q4-major/bin:$PATH
alias pwrmon='java -jar ~/nobackup/STMicroelectronics/STM32CubeMonitor-Power/STM32CubeMonitor-Power.jar'
alias cura='~/nobackup/cura/cura'
alias cube='~/nobackup/STM32CubeMX/STM32CubeMX'
```

