The process will overwrite `Variables.txt` with specific settings optimized for streaming from a desktop.

```c#
values["observerinterface"] = "AhliObs 0.66.StormInterface";
values["replayinterface"] = "AhliObs 0.66.StormInterface";
values["displayreplaytime"] = "false";
values["camerafollow"] = "false";
values["camerasmartpan"] = "false";
values["soundglobal"] = "true";
values["sound"] = "true";
values["soundui"] = "false";
values["MusicHeard"] = "1";
values["width"] = "1920";
values["height"] = "1080";
values["windowx"] = "55";
values["windowy"] = "55";
values["windowstate"] = "1";
values["cursorconfinemode"] = "2";
values["mousescrollenabled"] = "false";
values["mousewheelzoomenabled"] = "false";

```

The process will notify the operating system that it should not sleep or turn off the display.
The process will write some information to a text file about the current replay.
The process will kill the game after every game has ended.
The process will automate battlenet to launch the game.

The reason that the process is killed and re-launched via battlenet is because launching replays consecutively after each has ended causes the client to log out and it's simpler to stop the game, launch the game and select the replay.

The OCR is using the Windows Media OCR which is native to Windows. 
The Process uses the OCR for the Game Timer displayed at the top center of the game.

When using the Hots API replay provider, it downloads replay files to your local cache folder. This means if it comes across the same replay file again (because you forced a previous replay as a starting point) it will use the cache and not pay for the download from S3. 

The process does not delete any entries in the cache folder for the time being.

The cache folder is located by using the following powershell command:

```powershell
[System.IO.Path]::Combine($env:LOCALAPPDATA, "Temp", "HeroesReplay")
```
