## Smart-D-LED device communication.

#### Direct wifi (ON)
Direct connection from remote control to Smart-D-LED Wi-Fi access point

Default settings:
* IP address: 192.168.1.1 
* Port: 2390       

#### Direct wifi (OFF)   
Smart-D-LED is connected to a router, setup done via access point provisioning page.
* IP address: 192.168.X.X (IP is assigned by the router)
* Port: 2390 (Default port, can be changed) 

#### mDNS
...
#### Over the air update (OTA Update)
...

#### Basic communication structure
|KEY||COMMAND|DATA| (Default Key is 0x12FF)

KEY: 0x0000 -> 0xFFFF

COMMAND: 0x0000 -> 0xFFFF

DATA: Different for each command but the number of bytes is always pair. 


**Test via packet sender connected on the same network as the Smart D-LED device.**

1. Address: 192.168.X.X (SDLED address)
1. Port: 2390 (Default port)
1. Protocol: UDP

* Request Hello example (Direct wifi OFF)
* SENT: 12 FF A0 00
* RECEIVED: A0 00

## Consult mode_hex_command.h for additional command structure.


