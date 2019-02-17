# Welcome to the quickreactiongame wiki!

# Description

This is a very small project, intended to be used in secondary school classroom as a way to engage the students with electronics. Hence, it is supposed to be funny. Basically, it is an electronic game for up to 4 players build for Arduino UNO (the code is ready to add more players but Arduino UNO has a limited number of input/outputs). The player with the fastest reflexes will win the game.

# How it works

Each round, a LED will keep on blinking for a random period of time. When the LED stops blinking, the fastest player to push his/her button will win the round, adding one point to his/her own score. The game ends when a player gets three points. When a player pushes his/her button BEFORE the led ends blinking, he/she looses one point (if he/she has at least one). 

Using a buzzer, some basic sound effects enrich the game:
* A tone is played when a player wins a point
* A different tone is played when a player pushes the button too early
* A song (Mario level cleared) is played when a player wins the game

When the Arduino board is powered up (or a reset occurs), the player LEDs are tested.

# Compiling the software

You will need two external libraries. The first one is _TimerOne_, which can be downloaded and installed from the libraries manager of the Arduino IDE. The second one is [SongPlayer](https://github.com/rmm-tecno/SongPlayer). I have that code in a separated repository just to keep the game cleaner, and to make it easier to change the song in the future. To install the library just put the source files in a folder called "SongPlayer" inside the "libraries" folder.

The pins used for inputs/outputs are defined in the main file (pardilloelultimo.ino), in the _consts _section. 

# About the electronic set up

Just keep in mind these instructions:
* Use a voltage divider for the LED outputs (a 220 Ohms resistor would be ok)
* Use a pulldown resistor (or a pullup resistor) to connect the push buttons in order to avoid having pins connected _to the air_.
* The piezo-electric buzzer goes directly to the output pin and to GND.

