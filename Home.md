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

