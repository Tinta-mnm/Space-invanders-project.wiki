Mutinta Namaunga Namangonze 

STUDENTS ID: 22521579

1. PLAYER (DEFENDER) IMPLEMENTATION

My assigned requirement was to apply the player (defender) functionality in the Space Invaders game.

The requirement involved allowing the player to be able to move side to side, shoot multiple bullets continuously, implementing collision detection so that aliens are destroyed when hit by player bullets, and ensuring that the player loses a life and respawns when hit by an enemy bullet.

The player should be able to continue playing until all available lives have been used.

<img width="576" height="455" alt="Screenshot 2026-12-08 203941" src="https://github.com/user-attachments/assets/ebd276ee-86b4-41c2-b214-f8a45be25bd0" />

2.DEVELOPMENT AND IMPLEMENTATION 

During development, I worked on several features of the player.

* Player Movement

I made the player’s movement using keyboard inputs. The player can move left and right using the arrow keys. I also ensured that the player stays within the boundaries of the game window.

* Player Shooting

I made the shooting functionality using the spacebar. The player can shoot multiple bullets continuously rather than being restricted to one bullet at a time. A list is used to manage the bullets while they move upwards across the screen.

* Collision Detection

I made collision detection to identify when the player’s bullets hit the alien invaders. When a collision occurs, the alien is destroyed and removed from the game.

* Player Lives and Respawning

I made lives system where the player loses a life when hit by an enemy bullet. The player then respawns so that gameplay can continue until all available lives have been lost.


3. PROGRAMMING CONCEPTS USED

| Programming Concept | Explanation | How It Was Used in the Game |
|---|---|---|
| Variables | Store information that can change while a program runs. | Used to store the player's position, movement speed, bullet speed and remaining lives. |
| Functions | Reusable blocks of code that perform specific tasks. | Used to organise player movement, shooting and collision detection. |
| If Statements | Allow the program to make decisions based on conditions. | Used to check keyboard inputs, detect collisions and determine when the player loses a life. |
| Loops | Repeat instructions multiple times. | Used to continuously update the player's movement, bullet positions and game events. |
| Lists | Store multiple items within one variable. | Used to keep track of multiple bullets fired by the player at the same time. |
| Collision Detection | Checks whether two objects have touched or overlapped. | Used to detect when player bullets hit aliens and when enemy bullets hit the player. |
| Keyboard Input | Allows the program to respond to user key presses. | Used to control the player's movement using the left and right arrow keys and shooting using the spacebar. |
| Coordinates and Positioning | Determine where objects are located on the screen. | Used to position the player and control the direction and movement of bullets. |
| Boolean Values | Represent either True or False. | Used to manage game states and check whether certain conditions are met. |
| Pygame Rectangles | Represent objects using rectangular areas. | Used to define the player's position and assist with collision detection. |

4. CHALLENGES FACED

During development, I encountered challenges when implementing the shooting mechanics and collision detection. I needed to ensure that multiple bullets could be fired without interfering with each other.

One of the challenges I encountered during development was that the player's bullets were passing through the barriers without causing any damage. I needed to improve the collision detection so that the player's bullets could interact with the barriers correctly.

I worked on the collision detection to make sure that when a player's bullet hits a barrier, the barrier is reduced or damaged.

This helped me understand the importance of collision detection and how different game objects interact with each other.

Another adjustment I made was improving the player’s appearance and colour so that it was more visible against the background.

I addressed these challenges by testing different parts of the code, identifying errors and making adjustments where necessary.



5. TESTING 

The player functionality was tested to ensure that all implemented features worked as expected. Different tests were carried out to check player movement, shooting mechanics, collision detection and the lives system.

| Test No. | Test Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| 1 | Move player left | Player moves towards the left side of the screen. | Player successfully moves left when the left arrow key is pressed. | tested and passed |
| 2 | Move player right | Player moves towards the right side of the screen. | Player successfully moves right when the right arrow key is pressed. | tested and passed |
| 3 | Player boundary check | Player stays within the game window. | Player cannot move beyond the screen boundaries. |tested and passed |
| 4 | Player shooting | Player fires bullets when the spacebar is pressed. | Bullets successfully fire when the spacebar is pressed. | tested and passed  |
| 5 | Continuous shooting | Multiple bullets can appear on the screen simultaneously. | Multiple bullets appear on the screen while shooting continuously. | tested and passed|
| 6 | Player bullet collision | Alien disappears when hit by a player bullet. | Alien is successfully removed after being hit. | tested and passed |
| 7 | Enemy bullet collision | Player loses a life when hit by an enemy bullet. | Player's remaining lives decrease after being hit. |tested and passed |
| 8 | Player respawning | Player reappears after losing a life. | Player successfully respawns after being hit. | tested and passed|
| 9 | Game over | Game ends when all player lives are lost. | Game over screen appears after all lives are lost. |tested and passed|

[Screen Recording 2026-12-09 232437.zip](https://github.com/user-attachments/files/36132207/Screen.Recording.2026-12-09.232437.zip)


6. REFLECTIONS

Working on the player implementation helped me improve my understanding of Python and Pygame. I gained practical experience using variables, functions, loops, conditional statements, lists and collision detection.

I also developed my problem-solving and debugging skills by identifying errors and testing different features to ensure they worked correctly.

Overall, this task helped me understand how different programming concepts can be combined to create an interactive game.
