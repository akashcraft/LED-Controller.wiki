## Background

Most RGB LED Strips that have a Bluetooth receiver require an additional application to interface with. These are the mobile applications published by the manufacturer. Who knows what is running in the background in some dodgy looking application. So, I wanted to create my own application to interface with the LED Strips as a fun project.

## Getting LED MAC Address
Just as a reminder, some LED Strips do not come with a Bluetooth receiver. The tiny controller board in that plastic box may only contain your traditional IR receiver. Please confirm again before using LightCraft. 

With the pre-requisites out of the way, I recommend you use [nRF Connect](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=en_CA) to get your LED MAC Address. My LED name was QHM-0A9E and most models do follow this format.

<img width=450 src="https://github.com/user-attachments/assets/e146fcf4-04c1-430b-a36c-644e9f2718fb">

## Getting Characteristic UUID
Using nRF Connect, you can see several interfaces provided by the LED Strip. It maybe either read only or write only. We are interested in writing to the LED Strip. Open up a write interface and here you can send data packets directly to the LED.

<img width=250 src="https://github.com/user-attachments/assets/daedcf7b-8da0-4093-a051-60e4501accc6">
<br><br>
Now we need to figure out what packet to send to the LED? You may stop at this point and try connecting the LED in LightCraft just by the MAC Address and UUID alone. To configure Custom Operation Codes please refer this page.
<br><br>
<img width=250 src="https://github.com/user-attachments/assets/e9018dc0-cf64-4b89-a06c-00b2611ac12d">



