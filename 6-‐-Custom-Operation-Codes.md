## Custom Operation Codes
Here comes the fun part for those advanced users 🤓. This was added to make the application universal and not be restricted to one LED strip model giving more flexibility to users 💎.

### WireShark
Going back to the first [Connection guide page](https://github.com/akashcraft/LED-Controller/wiki/1-%E2%80%90-Connecting-LED-Strips), we stopped at finding the UUID interface of the LED Strips. To know what data packets should be sent to the LED strip. Install [WireShark](https://www.wireshark.org/download.html) and enable Android debugging on your phone. We will be capturing the Bluetooth HCI Snoop Log while sending commands to the LED strip from the original manufacturer's application.
<br><br>
<img width=250 src="https://github.com/user-attachments/assets/6b49c290-cfa2-4d98-a7b9-ebddb972c9a1">

### Bluetooth HCI Snoop Log
After you enabled android debugging, enable Bluetooth HCI Snoop Log. You will need to toggle Bluetooth on and off. You may manually extract the log using `adb` commands but it is much easier to do with WireShark. It also includes a built-in hex editor and viewer. Connect your phone with your PC and start capturing the log from WireShark.
<br><br>
<img width=650 src="https://github.com/user-attachments/assets/7c8ab554-f928-4ef5-b533-3dcde2b26791">

### Data Packet
Some trial and error is needed to pinpoint the exact packet. After selecting `Blue` on the manufacturer's application, you can see above that the data packet sent was `560000ff00f0aa`. Send more commands like `Green` and `Red`, and you will quickly notice the pattern formed as `5600ff0000f0aa` and `56ff000000f0aa`. So the range from the 3rd hexadecimal to the 8th hexadecimal contained the Hex Colour Code in the form of RGB.

You can try other commands and try noting down data packets for Pulsing, Flashing, On, Off, and so on. Use [nRF Connect](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&hl=en_CA) again to send the bytearray and verify if it works without the manufacturer's application.

### LightCraft Settings
Open the `Custom Operation Codes (Advanced)` settings in LightCraft. In the notepad that opens, change the operation codes you found. Only change the second entry of hexadecimal. Do not add spaces. An example is shown below.

```
Flash
trailing,bb,
rgb_flash,62,
all_flash,38,
white_flash,37,
purple_flash,36,
cyan_flash,35,
yellow_flash,34,
blue_flash,33,
green_flash,32,
red_flash,31,
eyesore_flash,30,
leading,44,
```

I have added a bit more flexibility for Single Colour Control, On, and Off functions. These accept any length of trailing and leading bytes. You can also specify the order in which RGB should be sent. For example, some LED strips use a BGR flipped format.

```
On
trailing_code,CC,
main,23,
leading,33,

Off
trailing_code,CC,
main,24,
leading,33,

Single
trailing,56,
order,r,g,b,
leading,00,F0,AA,
```


