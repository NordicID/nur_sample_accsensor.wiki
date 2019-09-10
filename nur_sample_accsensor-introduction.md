# Connect to reader

Enter the IP address of the reader in the IP field (currently discovery is not implemented in the sample application, so it actually needs to be the IP address). Press *Connect*. The *Status* field will change from **Disconnected** tot**Connected**.

Connect the Maxsonar Ultrasonic sensor to the USB port (either directly or via a HUB). The USB sensor is detected automatically (and can be connected at any point). In the sensors table, an entry with the name **UltrasonicMaxSonar** will appear. If the USB sensor is connected directly to the reader, the Source id will be 130 (if a USB hub is used, the source will be 130-133 depending on which USB port is used).

![image](https://user-images.githubusercontent.com/49953/64610662-758bbe80-d3d8-11e9-88ca-cb25719c1e70.png)

# Read raw sensor values

Select the **UltrasonicMaxSonar** entry in the table and press *Get Value*; the textbox besides *Get Value* will update with the current sensor reading.

![image](https://user-images.githubusercontent.com/49953/64611006-1e3a1e00-d3d9-11e9-8c5a-a93710b18804.png)

# Stream raw sensor values

In the *Configuration* box (while still having **UltrasonicMaxSonar** selected), change the *Mode* to **Stream Value** and press *Edit*. The entry in the *Sensor Values* table corresponding to the sensor (*Source* 130 in this case) will begin updating with the raw sensor readings.

![image](https://user-images.githubusercontent.com/49953/64611468-365e6d00-d3da-11e9-9455-36b8b71cf7a4.png)

# Apply Range filter in order to use it as a proximity sensor

To use the range sensor as a proximity sensor, change *Mode* to **Gpio + Stream value** and press edit. In addition, enable the Range filter by checking the Range *Enabled* checkbox, add *Lo/Hi* values (1000 == 1000mm == 1 meter) and press the Filter's *Edit* button. Now the *State* in the *Sensor Values* table will work as a proximity sensor in the following way:

* if the sensor measures less than *Lo* then *State* will change to 1
* if the sensor measures more than *Hi* then *State* will change to 0

Different values can be used for *Lo/Hi* in order to debounce the data (if you use the same values and an object is right at the filter theshold, the *State* value will toggle rapidly between 0/1; in some cases it may be better to have *Hi* a little bit higher than *Lo* to avoid this.

![image](https://user-images.githubusercontent.com/49953/64611549-5c840d00-d3da-11e9-96b4-933fde4942c0.png)

# Apply Time filter for debouncing

The *Time* filter can also be used for debouncing. The unit of the time filter is ms, so by enabling the Time filter and adding 1000 as *Hi/Lo* values (and pressing **Edit**), the sensor reading has to be stable (under/over the Range filter limits) for 1 second before the *State* changes.
