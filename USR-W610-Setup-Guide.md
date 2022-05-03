
![image](https://user-images.githubusercontent.com/6324545/166432076-71cd2998-5efd-443b-a107-51617fe0e8d2.png)


## Preparing the USR

1. Plug in the USR W610 into power wait 10-15 secs to boot
1. Using a laptop or desktop with wifi access search for and connect to the device’s wifi name. Normally USR-XXXX
1. Open a browser and navigate to 10.10.100.254 (normally printed on the back of the device)
1. Enter **Admin** / **Admin** for the username and Password
1. Click english top right to change to english
1. Under **STA Interface settings** click search and select wifi network (full screen recommended)
1. Enter wifi password in the Pass Phase box and hit apply
1. Under **STA Interface settings** - AP+STA Settings change to On and click apply
1. Under **Quick Connect** - Change Wifi Mode to STA - make sure you correct wifi network is set and click apply
1. Under **Device Management** - Click Restart

Using your routers device list or local ip scanner, find the ip address of the USR now on your local wifi network.

1. Type in your USR’s IP address while connected to your normal wifi network
1. When prompted enter Admin/Admin as the username and password
1. Under Mode Selection, change to STA Moda and under Data transfer Mode change to Modbus TCP ⇔ Modbus RTU
1. Under **AP Interface Setting** - change Security Mode from Disable to WOA2-PSK and set a Pass Phase in the box, this will secure the wifi for the device but allow you future direct access for future troubleshooting
1. Under **Application Settings** Match These settings (Click Apply after each section and then click Application Settings for each row, no need to reboot until you've completed them all):

![image](https://user-images.githubusercontent.com/6324545/166169789-88654417-bfc5-4ebe-941a-1e42d1929b44.png)
![image](https://user-images.githubusercontent.com/6324545/166169799-a0d2a5ca-c76d-4202-8e29-6cdf782b2bc3.png)



Change Socket B’s server IP to the IP Address of the USR Unit and port to 502 click apply for each selection of the settings.

You can now unplug and install the USR next to your inverter


## Connecting to your inverter

Connect a wire to pin 3 and 4 of your com port on your inverter and make sure pin 4 A goes to connection A on the USR RS485 port and 3 goes to port B on the USR

![image](https://user-images.githubusercontent.com/6324545/166169714-dc1d7a3f-dda1-4698-ba3c-a2aa076bd1be.png)

