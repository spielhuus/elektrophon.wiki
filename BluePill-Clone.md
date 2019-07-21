# Chinese BluePill Clone

Some of the BluePill boards from the chinese vegetable market come with a STM32 clone and without reset wiring. These boards dont work with the standard configuration of STM32Cube and System Workbench for STM32. 

# Warn : UNEXPECTED idcode: 0x2ba01477

* cd /path/to/open-ocd/0.10.0/share/openocd/scripts/target (/usr/local/Cellar/open-ocd in Mac, if you brew install-ed it)
* vim stm32f1x.cfg (or whatever floats your boat)
* change set _CPUTAPID 0x1ba01477 to set _CPUTAPID 0x2ba01477

# \*\* Unable to reset target \*\*

In the System Workbench for STM32 goto debug configurations under debug tab press show generator options then under reset mode choose software reset then the work bench will use a software reset using SWDIO pin instead of a hardware reset using RST pin.



