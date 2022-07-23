Prepring for the installation of the ramses_cc custom component is important, you will need some hardware and that will need to be setup properly.

## Dependencies 
*  Heating/Fan hardware:
   *  Compatible heating equipment such as Honeywell EVOHome or equivalent 
   *  Compatible fan equipment such as Orcon or IthoDaalderop
*  Domotics:
   *  HomeAssistant with physical access to a USB port on the HomeAssistant Machine
*  RF hardware:
   *  NanoCul USB Dongle Nanocul USB FTDI CC1101 868mhz (note 868mHz is very important) 
   *  Honeywell HGI80 USB module
   *  Custommade or homemade Arduino pro micro with CC1101 module

## Skillset 
You will need to be familiar with Homeassistant and know how to add custom components to your system. Ideally basic unix shell knowledge - or at least be able to follow the steps below. 

## Nice to have: 
The portainer add-in can make access to the CLI easier.

The installation of this add-on is pretty straightforward and not different in comparison to installing any other add-on.

*   Search for the “Portainer” add-on in the add-on store and install it. the add-on is only visible in "advanced mode". click on your user icon (lower left corner) and set the slider "advanced mode" to on.
*    Set the “Protection mode” switch to off.
*    Start the “Portainer” add-on.
*    Check the logs of the “Portainer” add-on to see if everything went well.
*    by default the homeassistant container is hidden. in settings unhide the homeassistant container. now it will appear in the tab "containers"
*    installation of ramses_cc must be done inside the homeassistant container. click on "exec console" in the quick actions next to the home assistant container. click on connect and a console will appear.

[Portainer add-on detailed instructions are here](https://github.com/hassio-addons/addon-portainer)


Ideally you should be able to place the dongle somewhere in your home it is likely to be able to communicate with all elements of your EvoHome system.  A good rule of thumb is to keep it close to your touch screen controler. 



## Hardware: 
Once you secure yourself a compatible USB dongle you will need to flash it with the correct software.
This is done on your PC by using the Arduino IDE. this is only applicable for the Nanocul dongle!

1.  Download and install the Arduino IDE software from https://www.arduino.cc/en/Main/Software 
    Consider installing from windows store, some people have issues running the download install version
1.  Run Arduino IDE
1.  Go to Files -> Preferences (Preferences under Arduino on macOS)
1. In the ‘Additional Board Managers URLs’ paste in this URL: https://raw.githubusercontent.com/ghoti57/evofw3_avr/master/package_evofw3_boards_index.json
1. OK
1. Tools -> Board -> Board Manager
1. Search for ‘evofw3’
1. Install
1.  Download the evofw3 firmware from https://github.com/ghoti57/evofw3 green Code button, download zip
1.  Extract the evofw3 files from the archive.
1.  Open evofw3 in Arduino ide, use File -> Open
1.  Plug your nanoCUL into a USB port on your computer with Arduino IDE
1. Click on the tools menu, should look like this:
`Board: "atmega328p (SW UART)" |
Processor: "atmega328p (5V, 16MHz)" |
Pinout: "Nano"  |
Bootloader: "OldBootloader"'
1.  Check board and processor as above 
1.  click Sketch->upload with dongle connected. 

Once you have this firmware on the board you can disconnect it from your PC and plug it into your Homeassistant machine.  Rememeber to try to locate this somewhere is it likely to be able to communicate with all your EVOHome components.

Continue to install the ramses_cc customer component in Homeassistant