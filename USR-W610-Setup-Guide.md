
![image](https://user-images.githubusercontent.com/6324545/166432149-8f7f7b08-77a7-4e5b-aee4-5620b82a3094.png)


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
1. Under **Mode Selection**, change to STA Moda and under Data transfer Mode change to Modbus TCP ⇔ Modbus RTU
1. Under **AP Interface Setting** - change Security Mode from Disable to WOA2-PSK and set a Pass Phase in the box, this will secure the wifi for the device but allow you future direct access for future troubleshooting
1. Under **Application Settings** Match These settings (Click Apply after each section and then click Application Settings for each row, no need to reboot until you've completed them all):

![image](https://user-images.githubusercontent.com/6324545/166432192-97b64b6c-ac24-453b-8b10-8de9e3d0a2f2.png)



Change Socket B’s server IP to the IP Address of the USR Unit and port to 502 click apply for each selection of the settings.

You can now unplug and install the USR next to your inverter


## Connecting to your inverter H1 or AC1

Connect a wire to pin 3 and 4 of your com port on your inverter and make sure pin 4 A goes to connection A on the USR RS485 port and 3 goes to port B on the USR

![image](https://user-images.githubusercontent.com/6324545/166169714-dc1d7a3f-dda1-4698-ba3c-a2aa076bd1be.png)

## Connecting to your inverter H3 or AC3

Connect a wire to pin 1 and 2 of your com port on your inverter and make sure pin 1 A goes to connection A on the USR RS485 port and 2 goes to port B on the USR

![image](https://user-images.githubusercontent.com/6324545/201890536-05519154-f4d1-476e-8d21-ce2701bfb6e5.png)



## Troubleshooting USR

- Use an [IP scanner](https://www.advanced-ip-scanner.com/) to locate your USR on the network
- Download annd install [modpoll](https://www.modbusdriver.com/modpoll.html#:~:text=modpoll%20is%20a%20command%20line,Linux%20PCs) to confirm your device and slave is working by running `c:\path-to-modpoll\modpoll.exe -m tcp -p 502 -a 247 -t 3 -0 -1 -c 16 -r 11000 192.x.x.x.x`

## Setting up to use Ethernet (Thanks [canton7](https://github.com/StealthChesnut/HA-FoxESS-Modbus/issues/106)!)

* Plug in the USR W610 into power without an ethernet cable attached wait 10-15 secs to boot
* Using a laptop or desktop with wifi access search for and connect to the device’s wifi name. Normally USR-XXXX
* Open a browser and navigate to 10.10.100.254 (normally printed on the back of the device)
* Enter Admin / Admin for the username and Password
* Click english top right to change to english
* Under Ethernet Setting - Set the Ethernet work mode to WAN port, Apply
* Under Mode Selection - Set AP Mode, Data Transfer Mode to Modbus TCP<=>Modbus RTU, Apply
* Under STA Interface Setting - Set AP+STA to Off, Apply
* Under Device Management - Click Restart, and connect an ethernet cable
* Using your router's device list or local ip scanner, find the ip address of the USR now on your local network.

* Type in your USR’s IP address while connected to your normal network
* When prompted enter Admin/Admin as the username and password
* Under AP Interface Setting - change Security Mode from Disable to WPA2-PSK and set a Pass Phase in the box, this will secure the wifi for the device but allow you future direct access for future troubleshooting
* Under Application Settings Match These settings (Click Apply after each section and then click Application Settings for each, no need to reboot until you've completed them all)