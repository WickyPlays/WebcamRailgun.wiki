This is the schema for Arduino Nano at the bare minimum, but other Arduino boards should have the similar setups, so don't worry about it (unless you are using a very custom board, obviously).

<img width="1920" height="1080" alt="gun_arduino" src="https://github.com/user-attachments/assets/3dd462e5-17fe-42c7-a578-43ca23225436" />

P.S: You can always add a pull-up resistors (preferably 1k ohm) to assist with the button handling.

The Arduino code is available via `arduino_gun_esp32/arduino_gun_esp32.ino`
Do remember to change the pin accordingly depending on which pin you are planning to wire to.