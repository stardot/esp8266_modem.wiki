## Programming:
The firmware is programmed using the Arduino IDE and requires ESP8266 libraries are installed.  Detailed installation instructions are here:

https://arduino-esp8266.readthedocs.io/en/latest/installing.html

The board behaves as a generic ESP8266 device. Set the programming parameters in the tools menu as follows:

>Board: "Generic ESP8266 Module">Flash Mode: "QIO"<br/>
>Flash Size: "4M (1M SPIFFS)"<br/>
>Debug port: "Disabled"<br/>
>Debug Level: "None"<br/>
>IwIP Variant: "v2 Lower Memory"<br/>
>Reset Method: "ck"<br/>
>Crystal Frequency: "26 MHz"<br/>
>Flash Frequency: "40MHz"<br/>
>CPU Frequency: "80MHz"<br/>
>Builtin Led: "2"<br/>
>Upload Speed: "115200"<br/>
>Erase Flash: "Only Sketch"<br/>
>Port: -> choose the right serial port<br/>

You need to program via a 3.3V TTL serial-USB cable which provides RTS and DTR signals along with TX and RX.  Connect the TTL-serial adaptor directly:

TX-TX<br/>
RX-RX<br/>
RTS-RTS<br/>
DTR-DTR<br/>
GND-GND<br/>

The FreeFi-232 must be powered up during programming either via the 5V power jumper (observe polarity!) or Micro-USB.

