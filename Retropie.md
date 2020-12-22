[Retropie](https://github.com/RetroPie) allows you to turn your Nintendo Switch (and other supported devices) into a retro-gaming machine. It builds upon Raspbian, EmulationStation, RetroArch and many other projects to enable you to play your favorite Arcade, home-console, and classic PC games with the minimum set-up. For power users it also provides a large variety of configuration tools to customize the system as you want.
(https://retropie.org.uk/)
(https://github.com/RetroPie/RetroPie-Setup)

Installation is simple with the megascript but takes a while since a default list of emulators are all built directly from source code on your device.

Power users can install RetroPie manually using the official instructions found on the github (WITHOUT doing a sudo apt-get dist-upgrade)
The instructions are here as well for reference:
>     
    sudo apt-get update
    sudo apt-get install git
    cd
    git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git
    cd RetroPie-Setup
    sudo ./retropie_setup.sh