Maya Proverbs
Student ID: 22319051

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

                        3. Programming Concepts Used:

Programming Concepts: | Explanation: | How did I   implement this   into my Barries?
-- | -- | --
Classes | I used   classes to define my barriers making them a blueprint for my objects | I   implemented classes into my barriers by using Barriers() class
Variables | I used variables to store information that   can be changed throughout the game | I implemented variables into my barriers   by storing the variables in x and y values by remaining their barrier health and colors.
Objects | I used objects that have their own attributes which   can be defined within a class | I implemented objects into my barriers by creating   each barrier to their own x and y value with its own positioning and heath while keeping the same methods.
Loops | I created a Nested Loop which is loop within a loop | I implemented Loops by defining   the rows between each column of each individual barrier using the 10 columns 
2d-Arrays | I created 2d-Arrays to store information within the   rows and columns | I implemented 2d-Arrays to define my barrier shape   and their health
Pygame                 Rectangles | I used Pygame rectangle to help   me define my barrier shape | I implemented Pygame Rectangles   to first define my barrier width and size before I made the barrier actually   shape
Functions | I used functions as well as methods to define my barriers | I implemented functions to design and identify the barrier   damage, and collision detection
Collision                  Detection | I used Collison Detection to determine   whether the objects overlap with each other | I implemented collision detection   between the bullets/lasers and my four green barriers

The very start of my code:
<img width="679" height="536" alt="eab538a1-b9e3-4d1b-8435-d80e8551e386" src="https://github.com/user-attachments/assets/84a45463-7267-42a4-a623-6aec12fede2d" />

            4.Challenges Faced:
              Throughout my coding, I encountered several of challenges which included positioning the four barriers evenly across the screen, understanding the y and x increasing and decreasing. For me to overcome these challenges I referred back to my lecture video while watching YouTube Videos as well. Another challenge, I faced was implementing the collision detectors to ensure each bullet was affected but they never disappeared. To fix this issue, I adjusted the dimensions of the barriers to ensure they were affected during game play.

           5. Testing and Teamwork:
                  After my section of the code was finished, I decide to do some trial and error just in case anything goes wrong. As shown in my GitHub, I tried to document every change and error I had encountered being that would be testing barrier damage, collision detection, color change, barrier shape and structure change, testing code with other as well as creating a test bullet by using Pygame. 

           6. Testing Table:

Testing Number: | Testing                Description: | Expected                   
-- | -- | --
1 | This included how barriers looked and positioned | Four evenly spaced green barriers
2 | Finding the correct barrier dimensions | Four green barriers fit appropriately   on the game screen
3 | Collison Detection | Collision causes damages, while if not being hit   causes no damage
4 | Barrier Health Detection | Health should decrease, while color   changes every time the barrier has been hit
5 | Player bullet collision | Barriers should diminish when the bullets hit after   three
6 | Laser collision | Barriers should diminish when the   laser hit after three
           - Testing the aliens and the Barriers: 
<img width="574" height="446" alt="Screenshot 2026-12-14 195950" src="https://github.com/user-attachments/assets/64ed6e73-41a2-41d3-92a0-f66a6d95c626" />

Results:
1. Eventually Passed
2. Failed after 4 times
3. Passed once integrated
4. Passed
5. Failed once integration testing - had to fix my code to meet Tintina's code 
6. Passed
     Although most of my test passed, I did have trouble making adjustments to fit my other teammates code due to the fact that we used to different methods and ideas of how we are going to work through our code. After this mistake I realized the importance of testing your code first as some problems were not defined until everyone started putting their code together. Finally, at the end all six-testing passed in order for our game to work.

             - Integrating everyone's final code:
<img width="412" height="340" alt="Screenshot 2026-12-14 200031" src="https://github.com/user-attachments/assets/52628984-2974-4780-b6d2-203a734a9f1a" />


           7. Conclusion (Reflections):
                 Developing the Space Invaders Game made me realize that organization and communication is very important while working with others. I was able to apply the knowledge I learned previously in Visual Basics and combine it with Nicks teaching in Python and Pygame. To add, I was able to overcome my challenges with multiple testing techniques, YouTube and lecture notes.


         







     