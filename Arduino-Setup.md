## Schematics

This is the schema for Arduino Nano at the bare minimum, but other Arduino boards should have the similar setups, so don't worry about it (unless you are using a very custom board, obviously).

<img width="756" height="425" alt="gun_arduino" src="https://github.com/user-attachments/assets/eacc6fa6-e09b-46bb-8f91-4b93c9cb1d5b" />

There will be 3 buttons on the top in order to have extra controls 
- More always better, as long as you can even hold your gun properly after...

2 buttons below represents trigger and reload.

P.S: You can always add a pull-up resistors (preferably 1k ohm) to assist with the button handling.

***
## How Arduino handles serial data and listeners
The way Arduino code works is that it will send a serial data depending on which button you have pressed. The code uses baud `115200` to read serial data, in the form of `TRIGGER:0`, `btn_ex_0:1` for example. `:0` = down, `:1` = up.

The Python code will then pick this data up and process the rest of the mapping.

You can always have Bluetooth module (HC-05, ...) or Wifi module (ESP-8266, ...) to send data remotely if you are planning to make portable gun.

***
## Where to find the .ino?
The Arduino code is available via `arduino_gun_esp32/arduino_gun_esp32.ino`
Do remember to change the pin accordingly depending on which pin you are planning to wire to.