name : ryhann
project : space invaders
contribution : aliens 


**introduction **
in this project i worked with 3 other people to create a game called space invaders in python, the aim of the game is for a player to be able to move side to side  while shooting alines, different aliens have different scores, the player should be able to shoot the aliens before they reach the barriers. The catch is the aliens speed increases as they die gradually.  the aliens  shoot back as well! the game includes alien types, a player, player and enemy bullets, collision detection, increasing enemy movement speed, and lastly a scoring system with a leaderboard.
<img width="1152" height="910" alt="image" src="https://github.com/user-attachments/assets/4290a793-cb28-4868-97eb-c08b98d41b15" />


the main features of the game include
* 3 alien types
* point values for every alien
* player being able to shoot
* aliens being able to shoot
* aliens having a formation and changing directions 
* aliens speed being able to increase when an alien dies
* collision detection between the players, aliens, and bullets 
* high score system and a leaderboard
* game- over and victory conditions
* player respawns while having a moment where they are not affected by alien bullets 


**screen settings**
    __imports __  

import pygame
import random
import sys

pygame was the main import that was being used throughout the code to help display graphics, handling what the player is putting into the game to make the invader move. Random was used to generate the random numbers to allow the aliens to shoot random bullets. Lastly, sys was used to close windows to end the game ect. 

initialising pygame
to ensure pygame  was operating i hd to use the pygame.init() to  ensure it was worked whenever i would like to use a different pygame function later on.
<img width="1648" height="738" alt="image" src="https://github.com/user-attachments/assets/e99aeefb-5e96-4acd-a6f9-742dddd0a764" />

next i had to do the screen dimentions whick would be very important for setting boundries for the alien, player, and bullets. the function pygame.display.set_mode() allows us to  set the title to space invaders

game constants 
* colour varibles
i had defined alot of colours that ight have been used later on in the game like white,green, yelow ect
i had to put them in the format(000,000,000) as thats how colours are represented from 0- 255
<img width="1356" height="690" alt="image" src="https://github.com/user-attachments/assets/8ab8ae38-3cd9-4431-983c-780e9f475545" />

I also set another game constant for fps to help know how much frames the game was going to move we set our game to 60 so it can have a retro game look like the original space invaders 


bullet settings 
i set the bullet speed, as well as the measurements, these are constants as they wont be changed later on in the program. i set the measurements to 2 pixels for the width and for the height 10. i also set the speed for bullets to be different so it enables them to move up/ down on the screen. i had to set the players bullets to be negative so they can travel up he screen towards the aliens. 
and i set a maximum for player bullets so the player cant just spam bullets, pacing the game out 

i also set the measurements for the aliens to set the height and movements, to ensure they are measured on the screen, as well as how far they drop when they hit a wall and the speed before increase.

alien types and scoring systems 
i set these so i have 3 distinct aliens as well as them being different shapes, having different colours, and scores. them being an alien, crab and octopus.
<img width="1560" height="1299" alt="image" src="https://github.com/user-attachments/assets/8c375cb7-810a-4ef0-8724-26f247a9fb37" />

drawing 

to draw the aliens i used: def draw_alien(surface, x, y, alien_type): to  be responsible for ensuring the aliens appear on the UI when the program is run x ,y, alien_type would be used through-ought the function to clarify the positions and what type of alien is being called.

alien patterns 
the alien patters use nested lists to create pixel-art designs. each pattern is supposed to hold a row of 0's and 1's to represent an image, 1 representing there would be the colour and 0 the absence.

drawing pixels
in this section two nested for loops are used through out the process moving between each row ,while the other loop checks every pixel individually in the row. when the statemnt contains a 1 it draws a small rectangle using pygame.draw.rect

<img width="1610" height="1842" alt="image" src="https://github.com/user-attachments/assets/75b55d97-6189-47b3-98c7-d7665393c6e2" />


**creating game objects **
_alien formation _

the enemies list  is used to store all the enemies  at the start of the game in a formation containing 3 rows of the different alien types. 

bullet lists
the lists of alien and player bullets would be displayed on the screen

game variables
i entered all the variables the game would be using later on,  like the game over, game won, timers, frame counters ect
these would be used to help with the UI, and scores/leaderboard
<img width="1643" height="948" alt="image" src="https://github.com/user-attachments/assets/21bd047d-703b-4d8a-8f17-f3985058e214" />

**helper functions ** and **enemy speed **

enemy speed was in a function called get_enemy_speed()  to control the aliens speed so the speed increases as each alien dies and gradually increase the speed. i used sum to  make sure that it counts the amount of aliens that are alive when doing the calculation. the reason on doing this is to increase the difficulty for the player as the game continues to help keep the game more thrilling and less repetitive. 

_**main game loop**_
the games main loop is in charge of running the game till it ends or the player quits.  it checks what the player inputs, updates the screen , moves in game objects, as well as handling the displays.
using a while loop makes the game continuously repeat until on of the conditions to end the program is met.
in the main loop i called the functions that was made before, keeping the code easier to maintain and interpret.

in the main loop i included event handling so the game knows when to end, and close the screen. by using pygame.quit and  sys.exit()

Screen.Recording.2026-12-09.232437.zip