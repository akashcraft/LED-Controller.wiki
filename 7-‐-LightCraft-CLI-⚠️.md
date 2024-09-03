> [!WARNING]
> `lightcraft_cli.py` is deprecated and will no longer be supported.

## LightCraft CLI
This is a light weight option intended to *just* send commands to the LED strips. It is very basic and requires more effort especially for the Media Player feature. On the plus side, it is very fast and reliable.

![image](https://github.com/user-attachments/assets/eda7186d-01d7-4cf3-b15f-9d1ad8b60bd6)

### Commands
For connecting to LED strip, the MAC Address and UUID are hard coded and needs to be changed manually. The program connects to the LED strip immediately upon running. It stays on `while` loop until you type `exit` or `quit` and connection is closed.

Here are all the commands which is comparable to the main GUI.

Command|Example
:---|:---
Single Colour Control|`red`,`255 0 0`
Hex|Not Supported
Flashing Control|`flash red`,`f red`,`f red 8`
Pulsing Control|`pulse red`,`p red`,`p red 8`
Music|`start`
Quit|`quit`,`exit`


### Media Player
> [!WARNING]
> Commands are processed synchronously with delay functions. It may be difficult to sync the media and LED strip exactly as there is no correlation between the two. You cannot control playback or send new commands until the media stops playing.

Rename your media and configuration files in the source code around line `Line 36`. The configuration files for the CLI and GUI versions are different and are not cross compatible. The format of the configuration file should be as follows. You need to create this file manually.

```
[delay in seconds] [any command from above]
[...more similar lines]
```
For added convenience you can repeat commands in the following example. Simply provide the delay, number of times to repeat, and a list of command strings from the table above.

```
0 p red 5
10.6 repeat 1 ["0 30 0 0","0.5 120 0 0","0.7 30 0 0","0.7 120 0 0","0.5 30 0 0","0.3 60 0 0","0.3 120 0 0"]
0.5 repeat 3 ["0.2 red","0.2 120 0 0","0.2 red","0.8 120 0 0"]
```

Wow, you kept on reading! Thank you for exploring my entire Wiki. Appreciate your interest and please do follow me on my socials!😃
