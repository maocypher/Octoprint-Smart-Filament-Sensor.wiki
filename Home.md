# Octoprint-Smart-Filament-Sensor Wiki
Welcome to the Octoprint-Smart-Filament-Sensor wiki!

## Connection script
To check if your sensor is connected properly you can run the delivered Python script [filament_motion_sensor_connection_check.py](https://github.com/maocypher/Octoprint-Smart-Filament-Sensor/blob/master/octoprint_smart_filament_sensor/filament_motion_sensor_connection_check.py).
- Download the script into your prefered folder:
``` BASH
curl https://github.com/maocypher/Octoprint-Smart-Filament-Sensor/blob/master/octoprint_smart_filament_sensor/filament_motion_sensor_connection_check.py --output filament_motion_sensor_connection_check.py
```
- Update the configuration values with your settings
- Exchange <Your pin> with your configured value
- Uncomment either GPIO.Board or GPIO.BCM depending on your configuration
``` Python
USED_PIN = <Your pin>
GPIO.setmode(GPIO.BOARD)
#GPIO.setmode(GPIO.BCM)
```
- To save some filament unload the filament from the printer, e.g. you can use some offcut
- Run the script

``` BASH
python3 filament_motion_sensor_connection_check.py
```

- Move the filament manually
Now you should see the output **Moving** or **No motion detected**

Test2