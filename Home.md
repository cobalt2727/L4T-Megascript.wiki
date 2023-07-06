## Welcome to the L4T Megascript wiki! Use the sidebar on your right to navigate through here.
### (or start with the [initial setup](https://github.com/cobalt2727/L4T-Megascript/wiki/Initial-Setup) )

<p align="center">
    <img src="https://github.com/cobalt2727/L4T-Megascript/raw/master/assets/L4T_Megascript-logo.svg" height=256 alt="L4T-Megascript Logo"
</p>

### Need some help or want to contribute?
You're in luck - we've got a Discord server: <a href="https://discord.gg/abgW2AG87Z">
    Join the <img src="https://img.shields.io/discord/719014537277210704.svg?color=7289da&label=Discord%20server&logo=discord" alt="Join the Discord server"></a>

### Below is a list of supported Megascript install scripts with a short description and link to the source.
[Scripts](https://github.com/cobalt2727/L4T-Megascript/wiki#scripts)
[Games And Emulators](https://github.com/cobalt2727/L4T-Megascript/wiki#games-and-emulators)
[Development](https://github.com/cobalt2727/L4T-Megascript/wiki#development)
[Extras](https://github.com/cobalt2727/L4T-Megascript/wiki#extras)
[Desktop Environments](https://github.com/cobalt2727/L4T-Megascript/wiki#desktop-environments)
## Scripts
**[Auto Updater](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/update.sh)**: Update/fix system packages and programs installed via the Megascript (run this frequently!) 

**[Pi-Apps](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/pi-apps.sh)**: An appstore containing 150+ apps compatible with L4T. The most popular app store for ARM computers. 

**[moonlight-qt](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/moonlight.sh)**: Stream games from your PC (NVIDIA GPUs use GeForce Experience on Windows (or Sunshine on Linux) AMD GPUs use Sunshine on Windows/Linux)! 

**[Discord (Webcord)](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/discord.sh)**: Discord Web App made in Electron 

**[Install custom themes](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/custom-theme-toolbox.sh)**: Script to build ocs-url to enable Install buttons on the Pling store and auto sync QT/GTK themes 

**[Box64](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/box64.sh)**: Box64 lets you run x86_64 Linux programs (such as games) on non-x86_64 Linux systems 

**[Aegisub](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/aegisub.sh)**: Cross-platform advanced subtitle editor 

**[LibreOffice Suite](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/libreoffice.sh)**: LibreOffice is a powerful and free office suite used by millions of people around the world to help you unleash your creativity and enhance your productivity. 

**[htop](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/htop.sh)**: A useful command line utility for viewing cpu/thread usage and frequency 

**[neofetch](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/neofetch.sh)**: Neofetch displays information about your operating system, software and hardware in an aesthetic and visually pleasing way. 

## Games And Emulators
**[Dolphin](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/dolphin/main.sh)**: Gamecube and Wii emulator, latest development version 

**[MultiMC (Minecraft Java)](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/minecraft_java_multimc.sh)**: Minecraft Launcher, Instance, and Mod Manager 

**[Minecraft Bedrock](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/minecraft-bedrock-appimage.sh)**: Android Minecraft Bedrock version. Ownership of the Google Play version required (1.16.X and up for ARM64 only systems) 

**[Metaforce](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/metaforce.sh)**: (WARNING - this script is experimental) An attempt to recreate the engine for Retro Studios' GameCube/Wii games, currently only supports Metroid Prime 1 with KB/M controls or a Wii U GC Adapter 

**[OpenMW](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/openmw.sh)**: An open source re-implementation and extension of the Gamebryo engine for Morrowind. 

**[SM64Port](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/SM64.sh)**: A native port of the classic game for the N64 (requires a ROM) 

**[Citra](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/citra.sh)**: 3DS emulator 

**[MelonDS](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/melonDS.sh)**: DS emulator which aims to provide fast and accurate Nintendo DS emulation 

**[SRB2](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/SRB2.sh)**: A 3D open-source Sonic the Hedgehog fangame built using a modified version of Doom 

**[SRB2Kart](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/SRB2Kart.sh)**: A kart racing game using SRB2 as a base 

**[RetroPie](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/retropie_auto.sh)**: Powerful frontend for both emulators and native programs alike 

**[Celeste (Pico-8 Port)](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/celeste_install.sh)**: A tight platforming game which lead to the development of Celeste 

**[Flappy Bird](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/flappy_install.sh)**: A game about a bird flying in between warp pipes 

**[Steam](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/steam.sh)**: WARNING: This emulates the x86_64 Linux version of Steam using Box64/86. Expect VERY poor performance on x86 32bit (Windows and Linux) games. 

**[SuperTux](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/ST2.sh)**: A 2D jump and run sidescroller game in a style similar to the original Super Mario games 

**[SuperTuxKart](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/supertuxkart.sh)**: SuperTuxKart is a free kart racing game that focuses on fun and not on realistic kart physics 

**[Xemu](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/games_and_emulators/xemu.sh)**: Original Xbox emulator 

## Development
**[Thonny Python IDE](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/development/thonny.sh)**: Thonny is an integrated development environment for Python that is designed for beginners 

**[VSCode](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/development/vscode.sh)**: Code editor redefined and optimized for building/debugging modern web + cloud applications 

**[Sublime Text](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/development/sublime-text.sh)**: Sublime Text is a sophisticated text editor for code, markup and prose 

**[Github CLI](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/development/github-cli.sh)**: GitHub's official command line tool 

## Extras
**[AntiMicroX](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/extras/antimicrox.sh)**: A graphical program used to map gamepad keys to keyboard, mouse, scripts and macros 

**[Barrier](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/extras/barrier.sh)**: Share your mouse and keyboard between multiple computers 

**[ALL THE SHOVELWARE](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/extras/almost_nineteen_entire_gigabytes_of_shovelware.sh)**: (WARNING: THIS IS LIKE 19 GB) Literally just installs all packages starting with games 

## Desktop Environments
**[Budgie Desktop](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/budgie.sh)**: Budgie's design emphasizes simplicity, minimalism and elegance 

**[Cinnamon Desktop](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/cinnamon.sh)**: (WARNING - this script is experimental) Cinnamon is a free and open-source desktop environment for the X Window System that derives from GNOME 3 but follows traditional desktop metaphor conventions 

**[LXDE](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/lxde.sh)**: (WARNING - this script is experimental) LXDE is a free desktop environment with comparatively low resource requirements 

**[Mate Desktop](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/mate.sh)**: (WARNING - this script is experimental) An Argentine user of Arch Linux started the MATE project to fork and continue GNOME 2 in response to the negative reception of GNOME 3, which had replaced its traditional taskbar with GNOME Shell 

**[Openbox](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/openbox.sh)**: (WARNING - this script is experimental) Openbox is a free, stacking window manager for the X Window System 

**[UKUI Desktop](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/ukui.sh)**: UKUI provides a simpler and more enjoyable experience for browsing, searching and managing your computer 

**[XFCE](https://github.com/cobalt2727/L4T-Megascript/blob/master/scripts/desktop_environments/xfce.sh)**: XFCE aims to be fast and lightweight while still being visually appealing and easy to use 

