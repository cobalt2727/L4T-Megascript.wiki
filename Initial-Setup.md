

# First things first, here's a guide to get you set up on installing Ubuntu to your Switch:
https://wiki.switchroot.org/en/Linux/Ubuntu-Install-Guide

## Install/Run the Megascript
If you are using a Nintendo Switch on L4T Ubuntu 3.4.0 or newer, you already have the L4T Megascript. Search your applications list for the <img src="https://raw.githubusercontent.com/cobalt2727/L4T-Megascript/master/assets/L4T_Megascript-logo-transparent.png" width="30"> icon.
### Option A (no terminal use needed, update to L4T 3.4.0+ for use on Nintendo Switch only - not applicable to other Tegra hardware):
1\. If you're already using 3.4.0, go directly to step 4. However, if you're on an older version (3.3.0 or lower), download the [3.4.0 Update Files](https://download.switchroot.org/ubuntu/switchroot-ubuntu-3.4.0-update_only-2021-07-23.7z) <br>
2\. Remove /bootloader/ini/01-ubuntu.ini file from the fat32 partition on sdcard.  
3\. Extract the update_only 7z file to the fat32 partition on your SD card (if you have no space, try removing all Ubuntu related files from the fat32 partition on your SD card, and try again).  
4\. Dump joycon pairing info in hekate (if you haven't ever done so).  
5\. Boot your Switch and you will have the L4T Megascript in your applications list, which you can select to run the Megascript. <br>

### Option B (works for [Jetson Nano](https://developer.nvidia.com/buy-jetson?product=jetson_nano) users, [Switchroot Focal](https://download.azka.li/nightly/focal/) beta testers, and most likely other Tegra hardware in Ubuntu - run the Megascript directly from the terminal just once and get an app icon for future launches):
Boot L4T on your device and open a terminal (Ctrl + Alt + T or open `Terminal` from the app list), then copy and paste the following command to automatically update dependencies and run the Megascript: (Hint: We've got a headless mode! If running over SSH with no display, remove "gui")
>
    bash <( wget -O - https://raw.githubusercontent.com/cobalt2727/L4T-Megascript/master/core_refactor2.sh ) "gui"

Note: do **not** run this command with `sudo` - the script will prompt for admin access as needed.

## An `L4T Megascript` application will be added to your system when you run the Megascript for the first time.
This can be found at `/usr/share/applications/` if you want to remove our .desktop file later, for any reason.
<br>

### IMPORTANT NOTE IF YOU GET ERRORS INVOLVING TURUL REPOSITORIES <br>
You are running an old and unsupported version of L4T Ubuntu, and should definitely update for the best experience. [Follow the steps above, Option A](https://github.com/cobalt2727/L4T-Megascript/wiki/Initial-Setup#option-a-no-terminal-use-needed-update-to-l4t-340-for-use-on-nintendo-switch-only---not-applicable-to-other-tegra-hardware)
<br>
<br>
We _**HIGHLY**_ recommend that you first run the initial setup script to ensure everything is in working order. <br>
Here's all the options included in that:
<br>
## Flatpak Setup+Fix
Workaround permissions issues due to options not supported in L4T Kernel <br>
Note that Flatpak applications (and Snaps) apparently have no hardware acceleration on Tegra platforms, so do NOT use them for anything complex like games (and we don't recommend that you use Snaps [at all](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/init.sh#L24)) <br>

## Joy-Con Mouse
Lets you use the Joy-Cons as - you guessed it - a mouse/keyboard. <Br>
Note: Joy-Cons, Switch Pro Controller, Dualshock 4 (wired only), XBox One Controller (wireless only), and Nintendo GameCube Controllers (when using the ToadKing Gamecube Driver) are currently supported. <Br>

Default button configs for Joy-Cons/Pro Controller (other controllers similar): 
| Button | Key |
|------------- | ----- |
| B | Left Click |
| A | Right Click|
| X | Middle Mouse Button|
| L | Volume Down|
| R | Volume Up  |
|ZR| Brightness Up|
|ZL| Brightness Down|
|D-PAD| Keyboard Arrow Keys|
|Screenshot| Turn the mouse off and on (leave off when playing games)| 
|Home | Escape |
|+| Enter |
|-| Back |
| Right Stick Click | F5 |
| Left Stick XY | Mouse XY |
| Right Stick XY | Scroll XY |
## SDL2
Installs SDL2.0.14 Debian binaries compiled on Switch hardware ([RetroPie SDL2.0.14 Fork](https://github.com/RetroPie/SDL/tree/retropie-2.0.14)). It's a _requirement_ for many games in the script (which is why it installs as part of the main L4T-Megascript as well as being included in the Initial Setup script.<Br>
### The following programs (and many others!) require SDL2:
SRB2, SRB2Kart, SuperTux2, Celeste (Pico-8 Port), Flappy Bird, SM64 Port, RetroPie (automatically installs with Retropie), Box64 <br>

## And that's all! You're all set to install just about any other program included in the Megascript. Check the individual wiki pages to read more on a particular game or program.
(If possible, you **definitely** want to hook up a USB keyboard and/or mouse to make setup easier...)