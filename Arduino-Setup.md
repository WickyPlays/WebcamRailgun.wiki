This is the schema for Arduino Nano at the bare minimum, but other Arduino boards should have the similar setups, so don't worry about it (unless you are using a very custom board, obviously).

<img width="756" height="425" alt="gun_arduino" src="https://github.com/user-attachments/assets/eacc6fa6-e09b-46bb-8f91-4b93c9cb1d5b" />

There will be 3 buttons on the top in order to have extra controls 
- More always better, as long as you can even hold your gun properly after...

2 buttons below represents trigger and reload.

P.S: You can always add a pull-up resistors (preferably 1k ohm) to assist with the button handling.

The Arduino code is available via `arduino_gun_esp32/arduino_gun_esp32.ino`
Do remember to change the pin accordingly depending on which pin you are planning to wire to.