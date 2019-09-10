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


