# Variables.txt

The process will overwrite `Variables.txt` with specific StormInterface settings.
It's important to customize the settings best suited for the stream prior to using `heroesreplay.exe`.

A backup of the original `Variables.txt` will be created in the same directory if it does not exist as `Variables.txt.bak`

The following variables can be of interest to change, such as windowed or full screen windowed, and cursor confined mode being turned off to stop any unintended scroll to occur.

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
# StormInterface

The `.StormInterface` created by [Ahli](https://sites.google.com/site/ahlismods/) is used which providers a much better observer/spectator experience.  
His work is [open source on github](https://github.com/Ahli/Galaxy-Observer-UI).

It provides detailed panels and a less bulky interface than the standard observer interface. Notable differences are the lack of talents visible other than the Heroic talents and mana and health is also visible at the top.

# Native Windows Calls

Native windows functions from `user32.dll`, `gdi32.dll` and `kernel32.dll` are used for the following reasons:

* Sending input to the Game Window (HotKeys)
* Copying image data from the Game Window for State detection (Start, Running, Paused, End)

# Running the process

* The process will automate launching the game via `heroesswitcher_x64.exe`
* The process will write some information to a text file about the current replay.
* The process will kill the game after every game has ended.

The reason that the process is killed and re-launched is because launching replays is much simpler than having to exit the current replay, go back to a menu in the existing game client, launch a new replay file, and there is strange behaviour which logs you out of the game session with battlenet, so its much simpler to just kill the process and re-launch per replay.

# OCR and Screen capture

The OCR is using the Windows Media OCR which is a native built in OCR Engine in Windows 10.  
The process uses the OCR for the Game Timer displayed at the top center of the game.  

A portion of a rendered frame is passed onto the OCR engine which returns the Timer.  
This timer is used to track the state of the game up until the end.  

A combination of the `WELCOME TO`, `MAP NAME`, and `HEROES` on the map loading screen is used to determine the start.
The the MVP/Award screen is used to determine the end state of the game.  

Screen capture is not using a hook like how Streaming Software hooks to a process. These require more complicated and sophisticated methods to acquire frames for minimal latency.  

This process uses two main ways to get a capture for OCR usage.

## CaptureFromScreen

This will capture the entire screen.

## Bitblt

This is a low level method supported by many devices, this allows other screens to be on top without causing a problem.  
This is the prefered approach to capturing the game. 
This should also be more efficient than `CaptureFromScreen`.

# HotsAPI

HotsAPI uses S3 to store replay files. To download these replay files, you must have an AWS account so that it can be charged for the downloads.

The cost is `$0.09/GB`.  
A replay file can be in the range of `0.4Mb` to `1.5Mb`, so you can get roughly `600 - 1000` replays per `$0.09`.  

When using the Hots API replay provider, it downloads replay files to a local cache folder. This means if it comes across the same replay file again (i.e you forced a previous replay id as a starting point) it will use the cache and not pay for the download from S3. 

The file format is `[REPLAY_ID][UNDER_SCORE][FILE_NAME_GUID].StormReplay`

The process does not delete any entries in the cache folder for the time being.  

The cache folder is located by using the following powershell command:

```powershell
[System.IO.Path]::Combine($env:LOCALAPPDATA, "Temp", "HeroesReplay")
```

# CLI usage

The CLI provides 3 different main commands, all with different options.

## Replay Providers

* HotsAPI Provider
* Directory Provider
* File Provider

## Validation 

The path to battlnet is not required, because the software uses the default application that is registered to handle `.StormReplay` files. The game is launched via Windows explorer under the hood.

The process must run with administrator privileges otherwise it cannot function properly.   
The `AWS_ACCESS_KEY` and `AWS_SECRET_KEY` is required if the `HotsAPI Provider` is used.  

![](https://github.com/HeroesReplay/HeroesReplay/raw/master/docs/terminal-one.png)
