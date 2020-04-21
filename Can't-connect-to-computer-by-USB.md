The reason may be your firmware not configured correctly,please edit your firmware:
- configuration.h:
  - "#define SERIAL_PORT **-1**" 
  - enable and set "#define SERIAL_PORT_2 **1**"
![CONNECT](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/CONNECT.png)
- Connect computer, if you not install CH340 drive, you need install it[CH340 Drive](https://raw.githubusercontent.com/makerbase-mks/Software/master/CH340G_USB%20Driver/CH340G_USB%E9%A9%B1%E5%8A%A8.rar)
- Connect is ok
![CONNECT OK](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/FAQ/CONNECT_OK.png)