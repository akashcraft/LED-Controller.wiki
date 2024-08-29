<img width=600px src="https://github.com/user-attachments/assets/bae4fb64-e2ea-4c79-ad48-da6e79a57d52">
<br><br>

> [!TIP]
> Switch between Remote, Alert, Player, and Settings using `Tab`

## Media Player

This feature allows you to play videos or music and also control the LED synchronously at specific predefined timestamps of the media 🎵. The process of loading a file and adding commands is easy but there are some limitations or information that you need to be aware of. Let us start with the top toolbar.

### Toolbar Controls

Button|Function|Description
:---|:---|:---
<img width=30 src="https://github.com/user-attachments/assets/d004a2a9-7067-4d71-935d-e69071e16201">|Load Media|Only `mp3` or `mp4` files are supported. Loaded files are remembered by default. You can change this behaviour in Settings. Corrupt media or configuration files are rejected. Commands are saved in `/Configurations/<MediaName>LightCraft.txt`. Make sure LightCraft has write access.
<img width=30 src="https://github.com/user-attachments/assets/dfdb9227-eb9f-4106-bf13-bc4205a0ad78">|Link Toggle|Control whether LightCraft should send commands to the LED during playback. For linking, LED needs to be connected first.
<img width=30 src="https://github.com/user-attachments/assets/823bb58e-43cc-47d7-a2f9-b276cea067d1">|Add Command|Add a new command at the seeker timestamp. If a command already exists at that timestamp, you will be asked choose another timestamp. By design, a single colour command of `Red` is created.
<img width=30 src="https://github.com/user-attachments/assets/06bbe0db-0ca0-4d8c-a111-23d594c5ee6c">|Seek Precision|Control seek precision for keyboard binding. Choose between `0.1s`, `0.5s`, `1s`, `2s`, `5s`, `10s`, or `30s`.
<img width=30 src="https://github.com/user-attachments/assets/67e3614b-e7bb-4ca8-9e02-b15084dff546">|Stop|Stop Playback. If media is a video, output window will be closed. Seeker position will be set back to `0`. LED strip will be set to the default colour chosen in settings.
<img width=30 src="https://github.com/user-attachments/assets/c75d5162-243f-4672-9253-e287de927fc4">|Play/Pause|Self Explanatory. LED strip will be set to the default colour chosen in settings.

### Available Commands

Primary|Secondary|Notes
:---|:---|:---
Single|Predefined Colours|Default value is `Red`
Hex|Valid Hex Code without `#`|Default value is `FF0000`
RGB|RGB values separated by `Space`|Default value is `255 0 0`
Pulse|Predefined Pulse Colours|Frequency also required. Default value is `10`.
Flash|Predefined Flash Colours|Frequency also required. Default value is `10`.
Repeat|Range - Two numbers separated by `hyphen`|Repeat value also required. Default value is `1`.


> [!NOTE]
> Repeated commands are not available for deletion and are also sent differently to the LED in the backend. They are not tied to the main event loop. Removing the Repeat command will restore normal operation. The specified range is indicated by a darker or lighter colour depending on the theme. You cannot add new commands within a Repeat block. You also cannot repeat a block which already contains another Repeat command.

### Row Actions

Button|Function|Description
:---|:---|:---
<img width=25 src="https://github.com/user-attachments/assets/a4b5db3b-e1c5-4b9e-933e-f89b8c5b78ab">|Save|Validate and save if the primary command was one of `Hex`, `RGB`, or `Repeat`.
<img width=25 src="https://github.com/user-attachments/assets/f7438587-7aff-4ec4-b567-dc0ac86fd397">|Failure|Shown if validation and save on a command fails.
<img width=25 src="https://github.com/user-attachments/assets/dc65f498-abed-4db9-aa0d-80dc742bdf9d">|Copy|Copy the existing command into current seeker position. Similar to `Add` but with added convenience.
<img width=25 src="https://github.com/user-attachments/assets/a8f4f45a-300a-4bb6-9512-431e42b9daff">|Delete|Delete the command. Not available if command is a part of Repeat block.

### Keyboard Shortcuts

Key|Function 
:---|:---
C|Connection Toggle
Space|Play/Pause Playback
S|Stop Playback
O|Load Media
A|Add Command
L|Link Toggle
← →|Seek Backward/Forwards
↑ ↓|Increase/Decrease Seek Precision
