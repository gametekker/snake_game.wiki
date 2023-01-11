This is a modified version of the Snake Game. The game involves a viper that is controlled by the player, moving though a large map. The viper eats items to increase score until it either dies (collides with something solid) or reaches maximum length. Generally the viper length increases when food is eaten. Written in C++, the game is compiled to an MBed with a ULCD display and a joystick - prototyped on a breadboard, the application is meant to be used as a handheld game.
## This video includes a full demonstration of gameplay:
https://youtu.be/wpyOpq2vrAQ
## The following project includes:
* compiled code for the Mbed
* Python program to turn png images to sprites that display on the mBed ULCD
*_png_to_sprite (useful for backgrounds, solid blocks)_ 
*_png_to_animation (useful for graphics that overlay onto other displayed images)_
## Some images of the game are shown below:
![Imgur](https://i.imgur.com/9j8dPdG.jpg)
<br>
_Above is a demonstration of the interactive menu screen. graphics that display on the uLCD created using png_to_sprite._
![Imgur](https://i.imgur.com/rQZH4kX.jpg)
<br>
_Above is a demonstration of the gameplay, the viper navigating around a custom map._