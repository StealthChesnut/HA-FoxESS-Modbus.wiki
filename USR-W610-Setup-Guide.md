Plug in the USR W610 into power wait 10-15 secs
Using a laptop or desktop with wifi access search for and connect to the device’s wifi name. Normally USR-XXXX
Open a browser and navigate to 10.10.100.254
Enter Admin / Admin for the username and Password
Click english top right
Under STA Interface settings click search and select wifi network (full screen recommended)
Enter wifi password in the Pass Phase box and hit apply
Under STA Interface settings - AP+STA Settings change to On and click apply
Under Quick Connect - Change Wifi Mode to STA - make sure you correct wifi network is set and click apply
Under Device Management - Click Restart


Using your routers device list or local ip scanner, find the ip address of the USR now on your local wifi network.


Type in your USR’s IP address while connected to your normal wifi network
When prompted enter Admin/Admin as the username and password
Under Mode Selection, change to STA Moda and under Data transfer Mode change to Modbus TCP ⇔ Modbus RTU
Under AP Interface Setting - change Security Mode from Disable to WOA2-PSK and set a Pass Phase in the box, this will secure the wifi for the device but allow you future direct access for future troubleshooting
Under Application Settings Match These settings:


Change Socket B’s server IP to the IP Address of the USR Unit and port to 502 click apply for each selection of the settings.

You can now unplug and install the USR next to your inverter



Connect a wire to pin 3 and 4 of your com port on your inverter and make sure pin A goes to connection A on the USR RS485 port and B goes to port B on the USR
