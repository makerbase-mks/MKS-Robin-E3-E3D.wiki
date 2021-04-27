# How to buy
- MKS PWC on Aliexpress  [MKS PWC](https://www.aliexpress.com/item/32853300039.html)

# Video Tutorials
- If display screen is LCD12864. It can be referred to [LCD12864 PWC](https://www.youtube.com/watch?v=_5F-S-nQG0s)

- If display screen is MKS TFT35. It can be referred to [MKS TFT35 PWC](https://www.youtube.com/watch?v=LgAlTOVyiQk)

# Work with LCD12864
- Wiring:

![MKS_Robin_E3D_PWCLCD](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/Robin%20E3D/MKS_Robin_E3D_PWCLCD.png)

- Firmware setting
    -  In Configuration.h：
       - Enable #define PSU_CONTROL
       - Set #define PSU_ACTIVE_STATE   HIGH

    -  Add the following text in pins_MKS_ROBIN_E3_common.h：
    ```
    #if ENABLED(PSU_CONTROL)
      #ifndef PS_ON_PIN
        #define PS_ON_PIN         PC5    //PW_OFF, you can change it to other pin
      #endif
      #ifndef KILL_PIN
        #define KILL_PIN          PB10    //PW_DET, you can change it to other pin
      #endif
      #define KILL_PIN_INVERTING  true     //true : HIGH level trigger
      #define KILL_PIN_STATE      KILL_PIN_INVERTING  
    #endif
    ```

- How to use it
    -  Add " **M81** " at the end of the gcode file
    -  When the gcode file is printed, 3d printer will automatically turning off

# Work with MKS TFT35
- Wiring:

![MKS_Robin_E3D_PWCTFT](https://github.com/makerbase-mks/MKS-Robin-E3-E3D/blob/master/hardware/Image/Robin%20E3D/MKS_Robin_E3D_PWCTFT.png)

- Firmware settings
    -  In Configuration.h：
       - Enable #define PSU_CONTROL
       - Set #define PSU_ACTIVE_STATE   HIGH

    -  Add the following text in pins_MKS_ROBIN_E3_common.h：
    ```
        #if ENABLED(PSU_CONTROL)
        #ifndef PS_ON_PIN
           #define PS_ON_PIN         PC5    //PW_OFF, you can change it to other pin
        #endif
    ```

- MKS TFT35 parameter setting
    -  Settings -> Config -> Advance -> power off dection module select **PWC**
    -  Settings -> Config -> Advance -> Auto Shutdown after print select **YES**

- How to use it
    -  When printing,Select Option in the print interface and set the PWC button Manual to Auto