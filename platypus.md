# The Platypus sensor board
* Invensense [MPU9250 IMU](http://www.invensense.com/products/motion-tracking/9-axis/mpu-9250/) (3D accelerometer, 3D gyroscope,  3D magnetometer, Temperature)
* Bosch [BME280](https://www.bosch-sensortec.com/de/homepage/products_3/environmental_sensors_1/bme280/bme280_1) (Humidity, Temperature, Barometric pressure)
* AMS [TSL2584TSV](http://ams.com/eng/Products/Light-Sensors/Ambient-Light-Sensor-ALS/TSL2584TSV) Ambient Visible/IR Light Sensor
* Maxim [MAX17043](https://www.maximintegrated.com/en/datasheet/index.mvp/id/6546) Battery Gauge
* Sharp [LS013B7DH03](http://www.sharpmemorylcd.com/1-28-inch-memory-lcd.html) 128x128 Low-Power Display [(Datasheet)](http://www.mouser.com/ds/2/365/LS013B7DH03%20SPEC_SMA-224806.pdf)
* or the Sharp [LS013B4DN04](http://www.sharpmemorylcd.com/resources/LS013B4DN04_Application_Info.pdf) 96x96 display


## Board schematic

![platypus_schematic](platypus_sch_small.png)

**Note:** In order to use the interrupt functionalities of the sensors, you may have to solder connections at the interrupt jumpers (J_IMU, J_BAT, J_ALS).

**Note:** Since we have changed the platypus board schematics multiple times throughout development, some boards may use a different I2C bus than others. If the sensors on your board don't work, try bus 6 instead of bus 1!

## Testing the sensors
There is a script that automatically tests all attached sensors that might help you to debug particular problems:  
setup according to [edison/package-control](https://github.com/pscholl/wsnlab/wiki/edison#3-package-control), then

    opkg update
    opkg install platypus-test
    platypus-test

## Getting started with the display
There are already C drivers for the display ([LcdDriver](https://github.com/pscholl/wsnlab/tree/master/platypus/firmware/LcdDriver)), 
that use a minimal graphics library ([grlib](https://github.com/pscholl/wsnlab/tree/master/platypus/firmware/GrLib)). An example program which initializes the display and draws some stuff could look like this (dsptest.c):

Note: If you have the smaller 96px version of the display, use the `Sharp96x96.h/.c` driver.

    #include "LcdDriver.h"
    #include "Sharp128x128.h"
    #include "grlib.h"

    int main(int argc, const char* argv[]) {
        HAL_LCD_initDisplay(); // init display
        tContext g_sContext;
        Graphics_initContext(&g_sContext, &g_sharp128x128LCD); // init display context

        Graphics_setForegroundColor(&g_sContext, ClrWhite); // foreground color (text, drawings, etc.)
        Graphics_setBackgroundColor(&g_sContext, ClrBlack); // background color
        Graphics_setFont(&g_sContext, &g_sFontFixed6x8); // font (see grlib font folder)

        Graphics_clearDisplay(&g_sContext); // clear the display
        Graphics_flushBuffer(&g_sContext); // flush the changes (clear at this point)

        Graphics_drawLine(&g_sContext,118,11,126,11); // example for a line
        Graphics_drawCircle(&g_sContext, 50, 50, 20); // example for a circle
        Graphics_drawString(&g_sContext, "hello world", 12, 40, 40, OPAQUE_TEXT); // example for some text

        Graphics_flushBuffer(&g_sContext); // flush the changes (draws)
        printf("Done\n");

        return 0;
    }

In a directory structure like this:

    - [name]/
      - GrLib/
      - LcdDriver/
      [name].c

compile the program with:

    gcc [flags] -c [name].c
    gcc [flags] -o [name] [name].o [all c files used]

    gcc -IGrLib/grlib -ILcdDriver -lmraa -c dsptest.c
    gcc -IGrLib/grlib -ILcdDriver -lmraa -o dsptest dsptest.o LcdDriver/LcdDriver.c LcdDriver/Sharp128x128.c GrLib/fonts/fontfixed6x8.c GrLib/grlib/context.c GrLib/grlib/display.c GrLib/grlib/line.c GrLib/grlib/circle.c GrLib/grlib/string.c

## Getting started with the IMU
Make yourself familiar with the IMU [datasheet](http://43zrtwysvxb2gf29r5o0athu.wpengine.netdna-cdn.com/wp-content/uploads/2015/02/MPU-9250-Datasheet.pdf) and especially the [register map](http://43zrtwysvxb2gf29r5o0athu.wpengine.netdna-cdn.com/wp-content/uploads/2015/02/MPU-9250-Register-Map.pdf)!

**Note:** Since we have changed the platypus board schematics multiple times throughout development, some boards may use a different I2C bus than others. If the sensors on your board don't work, try bus 6 instead of bus 1!

Some example C code that uses [mraa](http://iotdk.intel.com/docs/master/mraa/) to reset the IMU and read the current accelerometer values:

    #include "mraa.h"

    int main (int argc, const char* argv[]) {
        // init i2c comms
        mraa_i2c_context i2c = mraa_i2c_init(1); // i2c bus 1
        mraa_i2c_address(i2c, 0x68);
        uint8_t rx_tx_buf[2];

        // reset
        rx_tx_buf[0] = 0x6B; // power management 1
        rx_tx_buf[1] = 0x80; // set reset bit
        mraa_i2c_write(i2c, rx_tx_buf, 2);
        usleep(200000); // wait for reset

        // wakeup
        rx_tx_buf[0] = 0x6B; // power management 1
        rx_tx_buf[1] = 0x00; // unset sleep bit
        mraa_i2c_write(i2c, rx_tx_buf, 2);

        usleep(200000); // wait for new measurements

        // read raw accelerometer values
        uint8_t ax_rawH = mraa_i2c_read_byte_data(i2c, 0x3B);
        uint8_t ax_rawL = mraa_i2c_read_byte_data(i2c, 0x3C);
        uint8_t ay_rawH = mraa_i2c_read_byte_data(i2c, 0x3D);
        uint8_t ay_rawL = mraa_i2c_read_byte_data(i2c, 0x3E);
        uint8_t az_rawH = mraa_i2c_read_byte_data(i2c, 0x3F);
        uint8_t az_rawL = mraa_i2c_read_byte_data(i2c, 0x40);

        // convert high and low bytes to signed 16-bit integers
        int16_t ax_raw = (int16_t) ((ax_rawH<<8) + ax_rawL);
        int16_t ay_raw = (int16_t) ((ay_rawH<<8) + ay_rawL);
        int16_t az_raw = (int16_t) ((az_rawH<<8) + az_rawL);

        // convert to g
        float ax = ax_raw / 16384.0;
        float ay = ay_raw / 16384.0;
        float az = az_raw / 16384.0;

        printf("X: %f\n", ax);
        printf("Y: %f\n", ay);
        printf("Z: %f\n", az);

        return 0;
    }

Compile with `gcc -lmraa imutest.c -o imutest`.  

Code for the other sensors will work very similar to this, just look up the datasheets.
