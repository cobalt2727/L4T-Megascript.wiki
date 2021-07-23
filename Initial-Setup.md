

# First things first, here's a guide to get you set up on installing Ubuntu to your Switch:
https://wiki.switchroot.org/en/Linux/Ubuntu-Install-Guide

## Install/Run the Megascript
### Option A (no terminal use needed, for use on Nintendo Switch only - not applicable to other Tegra hardware):
On your PC, download the [update.tar.gz file included in this repo](https://github.com/cobalt2727/L4T-Megascript/raw/master/update.tar.gz). <br>
Access your switch SD card file from your PC (use Hekate UMS or an SD card reader). <br>
Open the `/switchroot/ubuntu` folder and make sure there are **NO** `update.tar.gz` or `modules.tar.gz` files present. <br>
(If those files do exist there, you already have pending L4T update files - boot L4T on your Switch then shutdown and access your SD card again.) <br>
Place the downloaded [update.tar.gz](https://github.com/cobalt2727/L4T-Megascript/raw/master/update.tar.gz) in `/switchroot/ubuntu` on your SD Card. <br>
<br>
Boot your switch and you will have the L4T-Megascript in your applications list which you can select to run the Megascript. <br>

### Option B (faster setup, should work on all Tegra hardware in Ubuntu - run the Megascript directly from the terminal just once and get an app icon for future launches):
Boot L4T on your Switch and open a terminal (Ctrl + Alt + T or open `Terminal` from the app list), then copy and paste the following command to automatically update dependencies and run the megascript: (hint: if running over ssh with no display, remove "gui")
>
    bash <( wget -O - https://raw.githubusercontent.com/cobalt2727/L4T-Megascript/master/core_refactor2.sh ) "gui"


## An application "L4T Megascript" will be added to your system when you run the Megascript for the first time.
This can be found at `/usr/share/applications/` if you want to remove our .desktop file later, for any reason.
<br>

### IMPORTANT NOTE IF YOU GET ERRORS INVOLVING TURUL REPOSITORIES <br>
You are running an old and unsupported version of L4T Ubuntu, and should definitely update for the best experience. A guide can be found here:
<br>
[L4T Ubuntu Install Guide](https://wiki.switchroot.org/en/Linux/Ubuntu-Install-Guide)
<br>
<br>
We HIGHLY recommend that you first run the initial setup script to ensure everything is in working order. <br>
Here's all the options included in that:
<br>
## Flatpak Fix
Workaround permissions issues due to options not supported in L4T Kernel

## JoyCon Mouse
Lets you use the joycons as - you guessed it - a mouse/keyboard. <Br>
Note: JoyCons, Switch Pro Controller, Dualshock 4 (wired only), XBox One Controller (wireless only), and Nintendo GameCube Controllers (when using the ToadKing Gamecube Driver) are currently supported. <Br>

Default button configs for JoyCons/Pro Controller (other controllers similar): 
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
Installs SDL2.0.14 debian binaries compiled on Switch hardware ([RetroPie SDL2.0.14 Fork](https://github.com/RetroPie/SDL/tree/retropie-2.0.14)). It's a _requirement_ for many games in the script (which is why it installs as part of the main L4T-Megascript as well as being included in the Initial Setup script.<Br>
### The following programs require SDL2:
SRB2, SRB2Kart, CSE2-Tweaks, SuperTux2, Celeste (Pico-8 Port), Flappy Bird, SM64 Port, RetroPie (automatically installs with Retropie), Box64 <br>
_List in progress_

## And that's all! You're all set to install just about any other program included in the Megascript. Check the individual wiki pages to read more on a particular game or program.
(If possible, you **definitely** want to hook up a USB keyboard and/or mouse to make setup easier...)