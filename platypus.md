# The Platypus sensor board
* Invensense [MPU9250 IMU](http://www.invensense.com/products/motion-tracking/9-axis/mpu-9250/) (3D accelerometer, 3D gyroscope,  3D magnetometer, Temperature)
* Bosch [BME280](https://www.bosch-sensortec.com/de/homepage/products_3/environmental_sensors_1/bme280/bme280_1) (Humidity, Temperature, Barometric pressure)
* AMS [TSL2584TSV](http://ams.com/eng/Products/Light-Sensors/Ambient-Light-Sensor-ALS/TSL2584TSV) Ambient Visible/IR Light Sensor
* Maxim [MAX17043](https://www.maximintegrated.com/en/datasheet/index.mvp/id/6546) Battery Gauge
* Sharp [LS013B7DH03](http://www.sharpmemorylcd.com/1-28-inch-memory-lcd.html) 128x128 Low-Power Display [(Datasheet)](http://www.mouser.com/ds/2/365/LS013B7DH03%20SPEC_SMA-224806.pdf)
* or the Sharp [LS013B4DN04](http://www.sharpmemorylcd.com/resources/LS013B4DN04_Application_Info.pdf) 96x96 display

## Testing the sensors
There is a script that automatically tests all attached sensors that might help you to debug particular problems:
[test script](https://github.com/pscholl/wsnlab/blob/master/platypus/firmware/test.sh)

## Getting started with the display
There are already C drivers for the display: [LcdDriver](https://github.com/pscholl/wsnlab/tree/master/platypus/firmware/LcdDriver), 
that use a minimal graphics library: 
[grlib](https://github.com/pscholl/wsnlab/tree/master/platypus/firmware/GrLib) 

Which can be used like this:

    HAL_LCD_initDisplay();
    tContext g_sContext;
    Graphics_initContext(&g_sContext, &g_sharp96x96LCD);
    Graphics_setForegroundColor(&g_sContext, ClrWhite);
    Graphics_setBackgroundColor(&g_sContext, ClrBlack);
    Graphics_setFont(&g_sContext, &g_sFontFixed6x8);
    Graphics_clearDisplay(&g_sContext);
    Graphics_flushBuffer(&g_sContext);
    Graphics_drawLine(&g_sContext,118,11,126,11); // example for a line
    Graphics_drawCircle(&g_sContext, 50, 50, 20); // example for a circle
    Graphics_drawString(&g_sContext, "hello world", 12, 40, 40, OPAQUE_TEXT); // some text
    Graphics_flushBuffer(&g_sContext);

    