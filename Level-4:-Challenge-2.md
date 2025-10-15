
![SW_avatar2](https://github.com/CodaKids/Python1/assets/127263132/2012f23a-876e-485a-9202-915795638335)

_**SideWinder** added this page on June 6, 2025_

<br>

Let's begin your second challenge for Level 4!

You are going to write code that will add asteroids to the game. You can even hide behind the asteroids and use them as a shield!!

To find the Level 4 Challenge 2 code template, open the **Level 4** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [SpaceWarsChallenge2.py](https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Level4/Challenges/Challenge2/SpaceWars_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2#write-your-own-code)
* [Copy the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2#copy-the-code)

# Explaining the Code

On Line 1, you will see the comment, _`#Runs the init.py file and imports the libraries`_. This tells you what Line 2 does.

On Line 2, _`from init import *`_, initializes the program with the **init.py** file. This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. It also imports a few different modules into the program, including _`pygame`_, _`sys`_, _`match`_, _`time`_, _`random`_, _`path`_, and _`os`_. It sets the global color valuables and the global variables (like the direction variables). It also creates a framework for the general classes and functions that the game uses.

This Line 2 statement allows you to use all the code in that file, for the rest of your program.

**NEW CODE**: On Line 4, you'll find the code definition, _`def update_asteroids(delta_time):`_ You're going to write this block of code (Lines 6-13) to define the _`update_asteroids()`_ function. You'll use the _`delta_time`_ argument to update the position of the asteroids in your game window. See the next section, "Write Your Own Code", for guidance.

On Line 15, you'll see the comment, _`#The Update method checks for all the key presses and button clicks`_. That's what most of the rest of the game code does! Lines 16-67 check for all your key presses and button clicks. It then takes action, based on the mouse and keyboard input.

On Line 16, _`def update(delta_time):`_ updates each time that a user presses a key or clicks a button with the mouse. 

On Line 17, _`for event in pygame.event.get():`_ starts a _`for`_ loop that runs for every event (keyboard press or mouse click) in this program file.

On Line 18, you'll see the comment, _`#Checks if you click the Replay button to play again`_.

On Line 19, _`check_replay_click(event)`_ checks to see if the user clicked the Replay button after the game ends.

On Line 20, you'll see the comment, _`#Checks if you closed the window`_. This comment describes Lines 21.

On Line 21, _`if event.type == pygame.QUIT:`_ checks to see if the user clicked the Exit button (a red X on PCs) to close the window. If so, then Line 22 runs.

On Line 22, _`stop()`_ stops the program from running. Line 22 only runs if the previous Line 21 is true.

On Line 23, the code comment, _`#Fires the two ships' weapons`_, explains that Lines 24-31 contain the code that checks if the attack buttons are pressed (Spacebar and Return), and then the code loads the related sound effects, plays them, and then fires the projectiles.

On Line 24, _`elif key_down(event, pygame.K_SPACE):`_ checks to see if the space key has been pressed. If it has, then the program runs the indented code in this _`elif`_ block (Lines 25-27).

On Line 25, the code _`pygame.mixer.music.load("Solutions/Level4/Challenges/Assets/LaserShoot1.wav")`_ runs if the user presses the Spacebar on the keyboard. This line loads **LaserShoot1.wav** sound file for the program to use.

On Line 26, _`pygame.mixer.music.play()`_ plays the sound that the program loaded.

On Line 27, _`fire_bullet(1)`_ fires the projectile for Player 1.

On Line 28, _`elif key_down(event, pygame.K_RETURN):`_ checks to see if the player presses the Return key. If so, then the program runs the indented code on Lines 29-31.

Line 29 is almost the exact same as Line 25. The code pygame.mixer.music.load("Solutions/Level4/Challenges/Assets/LaserShoot2.wav") loads the **LaserShoot2.wav** file for Player 2's attack. The only difference is the file name. The two files sound the same, but we kept them separate for a reason. You can skip ahead to Bonus Challenge for a little challenge to come up with your own projectile sounds!

On Line 18, you want to fire the bullet for player 2, look back at Line 15 and see what you need to change to make it fire the bullet for Player 2 instead of Player 1. 

On Line 22, _`#Rotates the Player 1 ship`_, describes what the next lines of code will do which is rotate Player 1's ship.    

On Line 23, _`if key_held_down(pygame.K_a):`_, checks to see if the "a" button has been pressed, and if it has, then it will run the following indented code.

On Line 24, _`MY.player1.add_rotation(ship_rotate * delta_time)`_, since the "a" key was pressed, this code will rotate Player 1's ship counter-clockwise.

On Line 25, _`elif key_held_down(pygame.K_d):`_, checks to see if the "d" key has been pressed, and if it has, then it will run the following indented code.

On Line 26, _`MY.player1.add_rotation(-ship_rotate * delta_time)`_, rotates Player 1's ships clockwise since there is a "-" next to the variable "ship_rotate" and also this code runs because the "d" key was pressed on the keyboard.

On Line 28, _`#Moves the Player 1 ship forward and backward`_, this describes what will be done in the next lines of code which is to move Player 1's ship forward and backward.

On Line 29, _`if key_held_down(pygame.K_w):`_, checks to see if the "w" key has been pressed, and if it has, the following indented line of code will be run.

On Line 30, _`MY.player1.add_velocity(MY.player1.rotation, ship_accel, ship_max_speed)`_, moves Player 1's ship forward, since the "w" key was pressed, using the acceleration and maximum speed variables.

On Line 31, _`elif key_held_down(pygame.K_s):`_, checks to see if the "s" key has been pressed, and as in Line 29, if it has, then the following line of indented code will run.

On Line 32, _`MY.player1.add_velocity(MY.player1.rotation, -ship_accel, ship_max_speed)`_, moves Player 1's ship backward, since there is a "-" next to the "ship_accel" variable.

On Line 34, _`#Rotates the Player 2 ship`_, you want to write the code for Player 2 to rotate the Nocturn ship counterclockwise (to the left). This line checks if Player 2 presses and holds the left arrow on the keyboard:

On Line 35, _`if key_held_down(pygame.K_LEFT):`_, checks if Player 2 presses and holds the left arrow on the keyboard.

On Line 36, _`MY.player2.add_rotation(ship_rotate * delta_time)`_, rotates Player 2's ship counter-clockwise, make sure to indent to the right (so that the line is seen by Python as part of the 'if' statement).

On Line 37, _`elif key_held_down(pygame.K_RIGHT):`_, checks is Player 2 presses and holds the right arrow on the keyboard, and if so, runs the following indented code.

On Line 38, _`MY.player2.add_rotation(-ship_rotate * delta_time)`_, rotates Player 2's ship clockwise, since there is a "-" next the the "ship_rotate" varaible.

On Line 40, _`#Moves the Player 2 ship forward and backward`_, describes what the next lines of code will do which is to move Player 2's ship forward and backward.

On Line 41, _`if key_held_down(pygame.K_UP):`_, checks to see if the up arrow on the keyboard is being pressed by Player 2, and if so, runs the following indented code.

On Line 42, _`MY.player2.add_velocity(MY.player2.rotation, ship_accel, ship_max_speed)`_, since the up arrow is being pressed, the ship for Player 2 moves forward.

On Line 43, _`elif key_held_down(pygame.K_DOWN):`_, checks to see if Player 2 is pressing the down arrow on the keyboard, and if so, the following indented code will be run.

On Line 44, _`MY.player2.add_velocity(MY.player2.rotation, -ship_accel, ship_max_speed)`_, since the down arrow is being pressed by Player 2, this line moves Player 2's ship backwards, since there is a "-" before the variable "ship_accel."

On Line 45, _`#Updates player objects on screen`_, describes what the next line of code does, which is to update the player objects on the screen.

On Line 46, _`update_players(delta_time)`_, is the actual code for updating the players on the screen, so that the scene displays all the players that are actually playing in the game.

On Line 50, _`# Updates player objects on screen`_, describes what the next line of code will do which is update the players that are needed on the screen.

On Line 51, _`update_players(delta_time)`_, updates the players on the screen, keep track of the different steps so that when you write this later, you can apply the steps to that update.

On Line 53, _`#Checks if bullets have been fired and updates their behavior on screen`_, describes what the next line of code does, which is checking and updating if the bullets have been fired.

On Line 54, _`update_bullets(delta_time)`_, is the actually code for checking and updating if the bullets have been fired, and also the behavior of those bullets, once they have been confirmed to have been fired.

On Line 56, _`# Updates asteroid objects on screen`_, gives you the instructions for what you will do for your challenge on the next line of code. 

On Line 57, this is where you write the code for the challenge given on Line 56. Look back at Lines 51 and 54, and think about what you need to change in order to update the asteroid objects on the screen.

On Line 59, _`# Check win condition`_, describes the next line of code, which is seeing which of the players won the game.

On Line 60, _`check_win()`_, is the actual code that displays who won based on the winning conditions.

On Line 63, _`#states`_, describes what the next lines of code do which is creating states that will eventually end the game.

On Line 64, _`Manager.register(sys.modules[__name__]) #The current file`_, registers the name of the current file and stores that in the manager module.

On Line 65, _`Manager.register(SpaceWars)`_, registers the result of the specific space wars game that was just played.

On Line 66, _`Manager.register(GameOver)`_, this is the code that tells the program that the game is over, and to restart the program which is what Lines 68 and 69 will do.

On Line 68, _`#run the game!`_, is a commented out line that describes that Line 61 will restart the game, allowing each player to play again.

On Line 69, _`Manager.run(SCREEN, WINDOW, BLACK)`_, resets the game back to beginning of the program, allowing the player, or players to play again.


# Write Your Own Code

To write the new instructions here.

You did it! You have successfully made the Space Wars game for two players!"

# The Final Code

I included a solution file for Level 4, Challenge 2. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Space Wars Challenge 2 - Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level4/SpaceWarsChallenge2_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Bonus Challenge: Customizing the Laser Sounds

We have yet another challenge for you! This is just to play with the code a little to get familiar with it and to see how you can make the game your own!

We mentioned earlier that we load the sound file on Line 25 (for Player 1's attack) and Line 29 (for Player 2's attack). The sound files (LaserShoot1.wav and LaserShoot2.wav are actually two copies of the same file! 

Your challenge is to look online and see if you can find a sound file that you like better for each of the ships (the Monarch and the Nocturn). If the files are both WAV files, then in the **Level4/Challenges/Challenge2/Assets** folder (on your computer), rename your files to "LaserShoot1.wav" (for Player 1's attack sound) and "LaserShoot2.wav" (for Player 2's attack sound). Drop them in the **Assets** folder and save over the other files. Then, run the game and listen to your new sounds!

Or, if they aren't WAV files (or if you don't want to save over them), then save the files in the **Assets** folder, using whatever file name you want. Then update the name of the Player 1 sound file on Line 25 (replace _`LaserShoot1.wav`_ with the name of your sound file) and update the name of the Player 2 sound file on Line 29 (replace _`LaserShoot2.wav`_ with the name of your sound file). Then run the code and listen to your new sounds!

# Next Steps

## More Level 4 Resources

In addition to this page, we also have Level 4 Help (for the main game, in the book), Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 4: Help](https://github.com/CodaKids/Python1/wiki/Level-4:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 4: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-4:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Turtle Graphics. 

* **[Level 4: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-4:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 4: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-4:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game!

* **[Level 4: Rewards](https://github.com/CodaKids/Python1/wiki/Level-4:-Rewards)** - If you completed the Space Wars project that we talked about in the car, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Space Wars Award digital download, to show off your accomplishment!

## Level 5

After you're completely done with Level 4 (did you do Challenge 1?), then it's time to move on to Level 5! While you read through Level 5 in your book, you can check out the resources from WHO?, as he teaches you how to build the Creeper Chase program:

* [Level 5: Creeper Chase: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)

You better be amazing by now at making a Space Wars game! I do have a reputation to uphold.

-- SideWinder