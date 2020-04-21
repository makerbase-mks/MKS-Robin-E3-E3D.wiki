# Install Vscode and Platformio
- How to edit build and upload  marlin 2.0 with [VsCode and PlatformIO](https://www.youtube.com/watch?v=KZZXaDGCWpo)
- 如何使用Vscode 和PlatformIO编译上传Marlin2.0 [点击这里](https://www.bilibili.com/video/BV1XK4y1C7k5/)

# Marlin firmware
- You can direct use bin file for Ender3 machines. [Down Robin E3 bin](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/tree/master/firmware/firmware%20bin%20for%20Ender3(TMC2209)) 
- You can download marlin2.0 firmware for ender3. [click download](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/tree/master/firmware/marlin2.0%20for%20Ender3)
- You can download official marlin2.0 from here [Marlin 2.x.x](https://marlinfw.org/meta/download/) and configure 
  - MKS Robin E3
    - platformio.ini："default_envs = **mks_robin_e3**"
    - configuration.h:"#define MOTHERBOARD **BOARD_MKS_ROBIN_E3**"
    - configuration.h:"#define SERIAL_PORT **-1**"  
    - configuration.h:enable and set value "#define SERIAL_PORT_2 **1**"
  - MKS Robin E3D
    - platformio.ini："default_envs = **mks_robin_e3**"
    - configuration.h:"#define MOTHERBOARD **BOARD_MKS_ROBIN_E3D**"
    - configuration.h:"#define SERIAL_PORT **-1**"  
    - configuration.h:enable and set value "#define SERIAL_PORT_2 **1**"
# Update marlin firmware
- Copy Robin_e3.bin file to root directory of TF card [from: Marlin -> .pio - > build -> mks_robin_e3(or mks_robin_e3d)]
- Reset or repower on update firmware

