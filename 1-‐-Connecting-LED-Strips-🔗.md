### Getting LED MAC Address
Just as a reminder, many LED strips do not come with a Bluetooth receiver. The tiny controller board in that plastic box may only contain your traditional IR receiver. Please confirm again before using LightCraft. 

With the pre-requisites out of the way, I recommend you use [nRF Connect](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=en_CA) to get your LED MAC Address. My LED name was QHM-0A9E and similar models do follow this format.
<br><br>
<img width=450 src="https://github.com/user-attachments/assets/e146fcf4-04c1-430b-a36c-644e9f2718fb">

### Getting Characteristic UUID
Using nRF Connect, you can see several interfaces provided by the LED strip which can be either read or write only. We are interested in writing to the LED strip. Open up a write interface and here you can send data packets directly to the LED.
<br><br>
<img width=250 src="https://github.com/user-attachments/assets/daedcf7b-8da0-4093-a051-60e4501accc6">

Now we need to figure out what packet should be sent to the LED? You may stop at this point and try connecting the LED strip in LightCraft just by the MAC Address and UUID alone. Should you wish to go further and configure Custom Operation Codes, please refer the [Custom Operation Codes guide page](https://github.com/akashcraft/LED-Controller/wiki/6-%E2%80%90-Custom-Operation-Codes-%F0%9F%92%BB).
<br><br>
<img width=250 src="https://github.com/user-attachments/assets/e9018dc0-cf64-4b89-a06c-00b2611ac12d">



