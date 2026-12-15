Maya Proverbs

     1. Barriers Implementation 

       Requirements:
       In the COM4008 Programming Concepts Assignment brief my requirement was to create four green barriers that should diminish every time they are shot by both the invader and the defender/player.
    The overall purpose of these four barriers is to provide protection for the player during the game.

      Design Implementation of the Barriers:
      Before coding and implementing my four barriers I decided to create a flowchart based on my assigned requirements. I also did research of my own about the original Space Invaders.   
      During the development stage, I worked on several of different feature of the four green barriers such as:
            1. Barrier Design: 
                  To begin, I created a class called Barriers so that way I can limit the amount of repetitive code I had during my development. In addition, I also used a 2d array to define their shape.
    Images:
<img width="597" height="464" alt="Screenshot 2026-12-05 041029" src="https://github.com/user-attachments/assets/015be268-865c-42b5-be15-174263801595" />

            2. Barrier Positioning:
                 Throughout my coding I used X and Y values to define that all the four green barriers were evenly spaced across the PyGame Screen.
            3. Barrier Health and Damage:
               Being that my requirement was to ensure that my barriers slowly diminish overtime it was important to show that by using 3 different colors to determine their health.
            4. Collision Needed:
                   In order to test my barriers damage and health, I used Pygame's colliderect() to determine whether a barrier has been hit by a bullet and when this is happening the health of the barrier should decrease as well as have a color change.
<img width="592" height="450" alt="Screenshot 2026-12-06 181519" src="https://github.com/user-attachments/assets/0c88365a-6643-4b75-ac55-256cece354e0" />

       Programming Concepts Use:



     