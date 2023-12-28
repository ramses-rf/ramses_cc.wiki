### Overview

> This is based upon the information available in the [evofw3] repo.

**evofw3 **is an opensource alternative to the HGI80, and provide additional features.

It uses an AVR microcontroller to interface to a TI CC1101 radio.

The code supports 16MHZ atmega328 and 8/16 MHz atmega32u4 platforms. The atmega328 uses a S/W UART to interface to the CC1101 while the atmega32u4 uses a H/W UART. If you have a choice, obtain the latter platform.

### Instructions

Download the **evofw3** repo to a folder on your PC.

Download and install the [Arduino IDE](https://www.arduino.cc/en/software) for your platform. At least verion **1.8.13** is required, but these instructions have been tested with **2.2.1**.

Configure the IDE to use the **evofw3** custom board definitions:
 - select `File`, `Preferences` to open the **Preferences** dialog box
 - paste the following link into the `Additional Board Manager URLs` text box: https://raw.githubusercontent.com/ghoti57/evofw3_avr/master/package_evofw3_boards_index.json
 - click on `OK` to close the dialog box

Open the **evofw3** project in the IDE:
 - select `File`, `Open...`
 - locate the file called `evofw3.ino` and select it
 - click on `Open` to open the sketch


Select Tools, Board, Boards Manager

type evofw3 in the search bar

Click on install in Evofw3 avr boards

Close Boards Manager

In Tools, Board you should now see Evofw3 avr boards.

Use Tools, Board, Evofw3 avr boards to select the appropriate avr controller type

Use Tools, Processor to select the correct speed variant

Use Tools, Pinout to select the appropriate connection variant.

Note that the first time you program an avr controller with evofw3 the COM port may change.

You can buy an Atmega32U4 + 868MHz CC1101 USB stick here https://indalo-tech.onlineweb.shop/