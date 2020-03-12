# TMC2209 SENSORLESS_HOMING
- If you need use this function, well, you need the following:
- The first, shorting cap connection DIAG and Drive IC Power select 3.3V power(Robin E3 TMC2209 drive is 3.3V power, but Robin E3D yon need select 3.3V power. In other word, MKS Gen_L V2.0/V2.1, MKS SGEN_L board's need setting the same)

- The second, marlin firmware's configuration.h define drive type is TMC2209
- The third, marlin firmware's configuration_adv.h enable SENSORLESS_HOMING
- The fourth, marlin firmware's configuration_adv.h set X_STALL_SENSITIVITY and Y_STALL_SENSITIVITY vlaue,usUally 100-130 between

# USB connect pronterface setting
- 