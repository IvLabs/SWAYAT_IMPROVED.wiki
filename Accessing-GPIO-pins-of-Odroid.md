Study the pins from link:http://odroid.com/dokuwiki/doku.php?id=en:xu3_hardware#expansion_connectors     
 
1)Create a GPIO file access.     
You can access GPIOs using sysfs interface.
echo 29 > /sys/class/gpio/export    

2)Configure the pin direction (in/out)
echo in > /sys/class/gpio/gpio29/direction    

3)Read a value    
cat /sys/class/gpio/gpio29/value       

4)output on GPIO#29          
echo out > /sys/class/gpio/gpio29/direction


for example:http://odroid.com/dokuwiki/doku.php?id=en:xu3_enhancement_gpio30