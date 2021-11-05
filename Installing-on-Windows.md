To run `bfit` on windows, we will install a ubuntu virtual machine on your windows installation, and run `bfit` from within that environment. 

## Enable Linux Subsystem

As described in [this article](https://www.laptopmag.com/articles/use-bash-shell-windows-10)

* Open Settings menu 
* Click "Update and security"
* Select "For developers" in left hand panel
* Enable "Developer mode"
* Open "Control Panel"
* Go to "Programs and Features"
     * Can also search "Programs and Features" directly from the start menu to get there
* Select "Turn Windows features on or off" in left hand panel
* Enable "Windows Subsystem for Linux"
* Reboot your machine

## Installing Ubuntu (or other)

* Open "Microsoft Store" app
* Search "Ubuntu" 
* Install
* Run Ubuntu by searching in start menu (Cortana search bar)
* Do first time setup: choose a username and password

## Installing Python Packages

* Install pip
    * `sudo apt install python3-pip`
* Install tkinter
    * `sudp apt install python3-tk`
    * May also need `sudp apt install python3.8-tk` depending on python version
* Install python packages
    * `pip install --user bfit`

## Enabling Xterm in Windows

* You need to install an xterminal server for windows to enable graphical displays. One such is available [here](https://sourceforge.net/projects/xming/). 
* Download and run `exe` file. 
* In your Ubuntu terminal prompt, add line to your `.bashrc` file: 
    * `export DISPLAY=localhost:0.0`
* Resource `.bashrc` or start a new shell
    * `source .bashrc`

## Run bfit

* `python3 -m bfit`

## Notes

* Your new linux VM can find your windows files mounted at `/mnt/c/Users/username`.