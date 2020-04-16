Before enable sensorless_homing function,tmc2209 need work on UART mode, how to set uart mode video:[click here](https://www.youtube.com/watch?v=vSgcH2wjCwY&t=55s)
- 1. short DIAG(axis use sensorless_homing function) and set Drive IC Power to 3.3V(MKS Robin E3D) 
![Robin E3 DIAG](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/MKS%20Robin%20E3%20DIAG.png)
![Robin E3D DIAG](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/MKS%20Robin%20E3D%20DIAG.png)

- 2. configuration.h define drive type is TMC2209
![TMC2209](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/TMC2209_TYPE.png)

- 3. configuration_adv.h enable SENSORLESS_HOMING; set X_STALL_SENSITIVITY and Y_STALL_SENSITIVITY vlaue,usUally 100-130 between
![SENSORLESS_HOMING](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/SENSORLESS_HOMING.png)

# USB connect pronterface setting
- configuration.h define SERIAL_PORT_2 1 and BAUDRATE
![CONNECT](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/CONNECT.png)
- Connect pronterface, if you install CH340 drive, you need install it[CH340 Drive](https://raw.githubusercontent.com/makerbase-mks/Software/master/CH340G_USB%20Driver/CH340G_USB%E9%A9%B1%E5%8A%A8.rar)
- Connect is ok
![CONNECT OK](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/CONNECT_OK.png)