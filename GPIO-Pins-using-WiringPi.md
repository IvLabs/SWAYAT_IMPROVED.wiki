### Follow these commands to install the WiringPi library of Odroid-xcu4
 $ git clone https://github.com/hardkernel/wiringPi  
 $ cd wiringPi  
 $ ./build  


### GPIO Pins according to WiringPi Library:
![](https://github.com/IVLABS/SWAYAT_IMPROVED/blob/master/circuit/gpio_wiringPi.JPG)

### To compile and run the codes:
// Compile : gcc -o <create excute file name> <source file name> -lwiringPi -lwiringPiDev -lpthread  
// Run : sudo .//<created excute file name>

### Following are the resources:
http://odroid.com/dokuwiki/doku.php?id=en:odroid-xu4  
http://odroid.com/dokuwiki/doku.php?id=en:tinkering_kit_light_level_meter_with_driver  
http://odroid.com/dokuwiki/doku.php?id=en:xu3_hardware_gpio