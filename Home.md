# What is the game?
Apple Baskets-
The aim of the game is to catch as many falling apples as possible.

# How do you win/lose?
When the timer of 60 seconds runs out you score is displayed on the screen.
Rotten apples also fall from the sky, these are bad and will cost you a life if you catch one in your basket.
You have three lives, if you use all your lives the game ends.

# what keys are used to play?
← & → arrow keys.

# What variables, constants, and functions are used?
## Variables--
playerXpos
playerXspeed
appleYpos
appleYspeed
rottenYpos
rottenYspeed

## Constants--
playerSize
appleSize
rottenSize

## Functions--
### Mainloop
if gameRun is true then run all functions inside it
if gameRun is false then display endgame score
### Player (Farmer) Move
if keypressed is true (eg left_key) then change playerXpos by playerXspeed
playerYpos and playerYspeed isn't needed as the player only needs to move left and right
### Make Enemy (Rotten Apples)
get all rotten apple (rotten) variables 
create enemy object that holds variables 
push enemy object into enemies array 
### Draw Apples
forEach loop through enemies array and draw using colorRect function 
### Move Apples

### Draw Enemies
forEach loop through enemies array and draw using colorRect function 
### Move Enemies
forEach loop through enemies array moving on the y pos
if enemy is out of bottom edge of canvas then move back to top and move down the screen again  
if touching player with more then 1 life remove life -- if touching player with 1 life remove the life and set gamerun to false
### Colour Rect 
draws rectangle gets x,y,w,h, color  

#  - add details to the functions
   e.g var playerXpos = num

