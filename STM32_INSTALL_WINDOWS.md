## Prepare Linux Host

on linux the arm compiler has to be installed. 

### install the ARM compiler

The gcc compiler contains tools for compiling, linking and building building code for MCU. Install these three packeges:

* gcc-arm-none-eabi
* binutils-arm-none-eabi
* libnewlib-arm-none-eabi

### archlinux

`
sudo pacman -Sy community/arm-none-eabi-binutils community/arm-none-eabi-gcc community/arm-none-eabi-gdb community/arm-none-eabi-newlib
`
debian/ubuntu

`sudo apt-get install gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi`


* []()
* []()
* []()

## Prepare Windows Host

## Install Software 

* [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) is a graphical tool that allows a very easy configuration of STM32 microcontrollers and microprocessors.

* [Eclipse IDE](https://www.eclipse.org/downloads/) Install the Eclipse IDE for C/C++ Developers
* [STM32CubeMx Eclipse plugin](https://my.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-configurators-and-code-generators/stsw-stm32095.html) install the file with the eclipse software manager.

   You must then create a new update site, to be able to install System Workbench for STM32 - Bare Metal Edition:

   * You should click on “Add:”
   * Then give a name to the update site (System Workbench for STM32 - Bare Machine edition) and set the location to http://ac6-tools.com/Eclipse-updates/org.openstm32.system-workbench.update-site-v2
   * Then click “OK” to create the update site

* [STSW-LINK009](https://www.st.com/en/development-tools/stsw-link009.html) This USB driver (STSW-LINK009) is for ST-LINK/V2 and ST-LINK/V2-1 boards and derivatives (STM32 discovery boards, STM32 evaluation boards, STM32 Nucleo boards).
* [ST-LINK-SERVER](https://www.st.com/en/development-tools/st-link-server.html) The ST-LINK server is an application to share the debug interface of a single ST-LINK board among several host applications, typically a debugging tool and a monitoring tool. Of course, two debugging tools cannot simultaneously control the same target, but both may have access to it, if appropriate connection settings are chosen.
* [STSW-LINK004](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-link004.html) STM32 ST-LINK Utility (STSW-LINK004) is a full-featured software interface for programming STM32 microcontrollers.
