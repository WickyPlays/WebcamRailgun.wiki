Hello everyone, Wicky's here!

# About WebcamRailgun

What is this?

WebcamRailgun is a computer vision project that transforms a webcam into a mouse/keyboard pointing device. The system uses classic OpenCV techniques to detect and track a target screen in the webcam feed, allowing the pointer direction to be mapped to mouse cursor coordinates or keyboard inputs; using a Flet-based GUI for easy configuration and button mapping.

This project was made on the fly as an idea when I was walking through an arcade station and thinking about how cool it would be to control a computer with a gun without ever buying one of the dedicated arcade gun or even a cabinet out there. 

And so I have tried to research the best way to doing such DIY. From seeing how camera functions, IR LED, compute technologies inside them, etc.. But given my country's limitations, I couldn't afford the necessity to even make a proper one. I also did look into Sinden Lightgun, and unfortunately, I could not afford them either...

With my mega brain (not really) and little bit of researches of Sinden Lightgun and how other arcade guns work, this project is born with the purpose of being able to craft your own lightgun without hassle.

## Requirements
+ A toy gun (doesn't really have to be a gun, but it's better in gun shape!)
+ A webcam. Any webcam should suffice as long as they are able to be connected with Python's OpenCV
+ An Arduino board. Any Arduino boards will work, but the smaller the better! (Nano, Pro Micro, ESP32, etc.)
+ Some wires
+ Some buttons
+ Knowledge of how Arduino works.
+ Knowledge of OpenCV
+ And a big brain to even try to handle this messy system here! 
