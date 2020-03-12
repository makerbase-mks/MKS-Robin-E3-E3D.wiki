# TMC2209 SENSORLESS_HOMING
- If you need use this function, well, you need the following:
- The first, shorting cap connection DIAG and Drive IC Power select 3.3V power(Robin E3 TMC2209 drive is 3.3V power, but Robin E3D yon need select 3.3V power. In other word, MKS Gen_L V2.0/V2.1, MKS SGEN_L board's need setting the same)
![Robin E3 DIAG](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/MKS%20Robin%20E3%20DIAG.png)
![Robin E3D DIAG](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/MKS%20Robin%20E3D%20DIAG.png)

- The second, marlin firmware's configuration.h define drive type is TMC2209
![TMC2209](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/TMC2209_TYPE.png)

- The third, marlin firmware's configuration_adv.h enable SENSORLESS_HOMING; set X_STALL_SENSITIVITY and Y_STALL_SENSITIVITY vlaue,usUally 100-130 between
![SENSORLESS_HOMING](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/SENSORLESS_HOMING.png)

# USB connect pronterface setting
- configuration.h define SERIAL_PORT_2 1 and BAUDRATE
![CONNECT](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/CONNECT.png)
- Connect pronterface, if you install CH340 drive, you need install it[CH340 Drive](https://raw.githubusercontent.com/makerbase-mks/Software/master/CH340G_USB%20Driver/CH340G_USB%E9%A9%B1%E5%8A%A8.rar)
- Connect is ok
![CONNECT OK](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/CONNECT_OK.png)