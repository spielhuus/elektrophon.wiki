the development of the module firmware is only targeted for Linux. It would be possible to setup the build chain in windows or any other operating system. The goal is it to have a lightweight build chain, editor, debugger and unit test framework

##  install the build tools on ubuntu linux


## add the qemu stm32 targets

```
cd ~/Projects #or any other folder
git clone https://github.com/beckus/qemu_stm32.git
cd qemu_stm32
sudo apt install libglib2.0-dev
git submodule update --init pixman
git submodule update --init dtc
./configure --enable-debug --target-list="arm-softmmu"
make
```
When there are warnings in the which break the build. add ```--disable-werror``` to the configure command.

