Prepring for the installation of th evohome_cc custom component is important, you will need some hardware and that will need to be setup properly.

## Dependencies 
> Compatible heating equipment such as Honeywell EVOHome or equivalent 
> HomeAssistant 
> NanoCul USB Dongle Nanocul USB FTDI cc1101 868mhz (note 869mHz is very important) 
> Access to a USB port on the HomeAssistant Machine 

## Skillset 
You will need to be familiar with Homeassistant and know how to add custom components to your system. Ideally basic unix shell knowledge - or at least be able to follow the steps below. 

## Nice to have: 
The portainer add-in can make access to the CLI easier.

The installation of this add-on is pretty straightforward and not different in comparison to installing any other add-on.

> Search for the “Portainer” add-on in the add-on store and install it.
>   Set the “Protection mode” switch to off.
>   Start the “Portainer” add-on.
>   Check the logs of the “Portainer” add-on to see if everything went well.

[Portainer add-on detailed instructions are here](https://community.home-assistant.io/t/home-assistant-community-add-on-portainer/68836)


Ideally you should be able to place the dongle somewhere in your home it is likely to be able to communicate with all elements of your EvoHome system.  A good rule of thumb is to keep it close to your touch screen controler. 



## Hardware: 
Once you secure yourself a compatible USB dongle you will need to flash it with the correct software.
This is done on your PC by using teh Arduino IDE

1.  Download and install the Arduino IDE software from https://www.arduino.cc/en/Main/Software 
1.  Download the evofw3 firmware from https://github.com/ghoti57/evofw3 
1.  Extract the evofw3 files from the archive and rename the directory to evofw3. 
1.  Open evofw3 in Arduino ide, should should be able to double click this file and it will load in The Adrduino IDE
1.  Set Tools -> Board = “Arduino Nano”
1.  Set Tools -> Processor = “ATmega328P (Old Bootloader)” 
1.  Check board and processor as above 
1.  Connect the board to a USB port on your PC 
1.  click Sketch->upload with dongle connected. 

Once you have this firmware on the board you can disconnect it from your PC and plug it into your Homeassistant machine.  Rememeber to try to locate this somewhere is it likely to be able to communicate with all your EVOHome components.

Continue to install the evhohome_cc customer component in Homeassistant