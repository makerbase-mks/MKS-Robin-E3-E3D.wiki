# Board connect
- MKS TFT series connect robin e3 or e3d by AUX-1
- MKS TFT系列屏连接到E3或者E3D通过AUX-1接口

# Firmware setting
- Setting in configuration.h file
- 在configuration.h文件在设置
  - SERIAL_PORT to -1    //此处设置为-1
  - SERIAL_PORT_2 to 1, because Robin e3 and e3d AUX-1 use STM32 USART1  //设置为1
  - Setting BAUDRATE 250000, must be settings are the same as MKS TFT  //波特率保持和触屏一致