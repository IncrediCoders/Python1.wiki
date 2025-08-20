
![SW_avatar7](https://github.com/CodaKids/Python1/assets/127263132/2dda4366-a4b7-4c61-8d87-51dd1c3966cc)

_**SideWinder** added this page on June 6, 2025_

<br>

Let's begin your first challenge for Level 4!

You are going to add the sounds of the bullet for both Player 1 and Player 2 in the Space Wars game!

To find the Level 4 Challenge 1 code template, open the **Level 4** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [SpaceWarsChallenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level4/Challenges/Challenge1/SpaceWarsChallenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1#write-your-own-code)
* [Copy the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1#copy-the-code)

# Explaining the Code

On Line 1, you will see a comment, _`#Runs the Init.py file and imports the libraries`_. The next line of code imports the libraries and runs the **init.py** file.

On Line 2, _`from init import *`_, initializes the **init.py** file. This file includes code that sets up the file path for the images, gets the fonts ready for this game, sets the window size, and loads the images. It also sets the global colors and directions, it includes some helper logic for the game, and it defines the classes that we use in this game. This statement on Line 2 allows you to use all the information in that file, for the rest of your program.

On Line 4, you will see the comment, _`#The Update method checks for all the key presses and button clicks`_.

On Line 5, the statement _`def update(delta_time):`_ updates each time that a key is pressed (to control the ships) or a button is clicked (to restart the game or close the window), and it will continue to check throughout the program.

On Line 6, _`for event in pygame.event.get():`_ starts a _`for`_ loop that checks what the event was for each time that an event occurs (including button presses and mouse clicks).

On Line 7, you will see the comment, _`#Checks if you click the Replay button to play again`_. The next line of code checks to see if the user clicked the replay button at the end of the game.

On Line 8, _`check_replay_click(event)`_ checks to see if the user clicked the replay button.

On Line 9, you will see the comment, _`#Checks if you closed the window`_. The next line of code checks to see if the user closed the window (clicked the X in the upper right) to end the game.

On Line 10, _`if event.type == pygame.QUIT:`_ checks to see if the user closed the window. If the user does click the exit button on the window, then Line 11 runs...

On Line 11, _`stop()`_ stops the program from running and closes the window.

On Line 12, you'll see the comment, _`#Fires the two ships' weapons`_. The next lines of code (the _`elif`_ block) will fire the two ships' weapons.

On Line 13, _`elif key_down(event, pygame.K_SPACE):`_ checks to see if the space key has been pressed. If it has, then the program runs the indented code below this line. This is the code that we say is in this _`elif`_ block on Lines 13-17.

# Copy the Code

On Line 14, you should see the comment, _`#TODO: Write code here to add sound when firing the Player 1 weapon`_. On Lines 15-16, you'll write the code to add the laser sound for Player one.

On Line 15, **_write the following code_** on the same indentation level as Line 14:

   ``` python   
   pygame.mixer.music.load(get_file("Assets\LaserShoot1.wav"))
   ```
You're using the _`mixer`_ object in the _`pygame`_ module to load in your sound file. We provided the file in the **Assets** folder. 

**NOTE:** Try changing the sound file! Change or create your own sound file (such as a WAV file) and then add it to the **Assets** folder. Change Line 15 to use the file name of your sound file. After you finish building this game, try it out and see what your ship's weapon sounds like!

On Line 16, _**write the code**_ _`pygame.mixer.music.play()`_ at the same indentation level as Lines 14-15. This line plays the laser sound that you just loaded!

On Line 17, you'll see the _`fire_bullet(1)`_ function. This line fires the projectile for Player 1.

On Line 18, _`elif key_down(event, pygame.K_RETURN):`_ checks to see if the Enter/Return key has been pressed. (It's an Enter key on a PC and a Return key on a Mac.) If the key has been pressed, then the program runs the indented code below this line.

On Line 19, you'll see the code comment, _`#TODO: Write code here to add sound when firing the Player 1 weapon`_.

On Line 20, you'll write the code that fires the bullet for Player 2's ship. What from Line 15 needs to be changed to complete this? Give up? It's the file name! _**Write out the code from Line 15 onto this line**_.
* Make sure this line is indented at the same level as Lines 14-17 and Line 19. 
* Make sure you change the name of the sound file to _`LaserShoot2.wav`_ instead.

On Line 21, _**type in the code from Line 16**_. It's the same line of code! Make sure you write this code at the same indentation level as Lines 14-17 and 19-20. 

Line 22 fires the bullet for Player 2. The only difference from Line 17 is that the argument passed in the function is _`2`_ instead of _`1`_, which represents Player 2 instead of Player 1. 

==== I'm here






# Copy the Code

On Line 20, _`#Rotates the Player 1 ship`_, describes what the next lines of code will do which is rotate Player 1's ship.     

On Line 21, _`if key_held_down(pygame.K_a):`_, checks to see if the "a" button has been pressed, and if it has, then it will run the following indented code.

On Line 22, _`MY.player1.add_rotation(ship_rotate * delta_time)`_, since the "a" key was pressed, this code will rotate Player 1's ship counter-clockwise.

On Line 23., _`#TODO: Copy the code here for the Player 1 ship to rotate clockwise`_, indicates where you will write the code for allowing Player 1's ship to rotate clockwise

On Line 24, _`elif key_held_down(pygame.K_d):`_, checks to see if the "d" key has been pressed, and if it has, then it will run the following indented code.

On Line 25, _`MY.player1.add_rotation(-ship_rotate * delta_time)`_, rotates Player 1's ships clockwise since there is a "-" next to the variable "ship_rotate" and also this code runs because the "d" key was pressed on the keyboard.

On Line 27, _`#Moves the Player 1 ship forward and backward`_, this describes what will be done in the next lines of code which is to move Player 1's ship forward and backward.

On Line 28, _`if key_held_down(pygame.K_w):`_, checks to see if the "w" key has been pressed, and if it has, the following indented line of code will be run.

On Line 29, _`MY.player1.add_velocity(MY.player1.rotation, ship_accel, ship_max_speed)`_, moves Player 1's ship forward, since the "w" key was pressed, using the acceleration and maximum speed variables.

On Line 30, _`#TODO: Copy the code here for the Player 1 ship to move backward`_, indicates where you will copy the code for move Player 1's ship backwards.

On Line 31, _`elif key_held_down(pygame.K_s):`_, checks to see if the "s" key has been pressed, and as in Line 29, if it has, then the following line of indented code will run.

On Line 32, _`MY.player1.add_velocity(MY.player1.rotation, -ship_accel, ship_max_speed)`_, moves Player 1's ship backward, since there is a "-" next to the "ship_accel" variable.

On Line 34, _`#Rotates the Player 2 ship`_, you want to write the code for Player 2 to rotate the Nocturn ship counterclockwise (to the left). This line checks if Player 2 presses and holds the left arrow on the keyboard:

On Line 35, _`#TODO: Write the code here to rotate the Player 2 ship`_, indicates where you will copy the code described on Line 34.

On Line 36, _`if key_held_down(pygame.K_LEFT):`_, checks if Player 2 presses and holds the left arrow on the keyboard.

On Line 37, _`MY.player2.add_rotation(ship_rotate * delta_time)`_, rotates Player 2's ship counter-clockwise, make sure to indent to the right (so that the line is seen by Python as part of the 'if' statement). 

On Line 38, _`elif key_held_down(pygame.K_RIGHT):`_, checks is Player 2 presses and holds the right arrow on the keyboard, and if so, runs the following indented code. 

On Line 39, _`MY.player2.add_rotation(-ship_rotate * delta_time)`_, rotates Player 2's ship clockwise, since there is a "-" next the the "ship_rotate" varaible.

On Line 41, _`#Moves the Player 2 ship forward and backward`_, describes what the next lines of code will do which is to move Player 2's ship forward and backward.

On Line 42, _`#TODO: Write the code here to move the Player 2 ship`_, indicates where you will write the code described on Line 41.

On Line 43, _`if key_held_down(pygame.K_UP):`_, checks to see if the up arrow on the keyboard is being pressed by Player 2, and if so, runs the following indented code. 

On Line 44, _`MY.player2.add_velocity(MY.player2.rotation, ship_accel, ship_max_speed)`_, since the up arrow is being pressed, the ship for Player 2 moves forward.

On Line 45, _`elif key_held_down(pygame.K_DOWN):`_, checks to see if Player 2 is pressing the down arrow on the keyboard, and if so, the following indented code will be run.

On Line 46, _`MY.player2.add_velocity(MY.player2.rotation, -ship_accel, ship_max_speed)`_, since the down arrow is being pressed by Player 2, this line moves Player 2's ship backwards, since there is a "-" before the variable "ship_accel."

On Line 48, _`#Updates player objects on screen`_, describes what the next line of code does, which is to update the player objects on the screen.

On Line 49, _`update_players(delta_time)`_, is the actual code for updating the players on the screen, so that the scene displays all the players that are actually playing in the game. 

On Line 51, _`#Checks if bullets have been fired and updates their behavior on screen`_, describes what the next line of code does, which is checking and updating if the bullets have been fired.

On Line 52, _`update_bullets(delta_time)`_, is the actually code for checking and updating if the bullets have been fired, and also the behavior of those bullets, once they have been confirmed to have been fired. 

On Line 54, _`# Check win condition`_, describes the next line of code, which is seeing which of the players won the game.

On Line 55, _`check_win()`_, is the actual code that displays who won based on the winning conditions.

On Line 58, _`#Registering the states`_, describes what the next lines of code do which is creating states that will eventually end the game.

On Line 59, _`Manager.register(sys.modules[__name__]) #The current file`_, registers the name of the current file and stores that in the manager module.

On Line 60, _`Manager.register(GameOver)`_, this is the code that tells the program that the game is over, and to restart the program which is what Lines 62 and 63 will do. 

On Line 62, _`#run the game!`_, is a commented out line that describes that Line 61 will restart the game, allowing each player to play again.

On Line 63, _`Manager.run(SCREEN, WINDOW, BLACK)`_, resets the game back to beginning of the program, allowing the player, or players to play again.

You did it! You have successfully added the sounds of the bullet for Player 1 and Player 2 in the Space Wars game!"

# The Final Code

I included a solution file for Level 4, Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Space Wars Challenge 1 - Solution file](https://github.com/CodaKids/Python1/blob/master/Solutions/Level4/Challenge1/SpaceWarsChallenge1_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

## Take the Next Challenge!

Next, you can take on Level 4, Challenge 2! In this challenge, you are going to write code that will allow two players to play the Space Wars game together! (Why not play this fun game with another person?)

* [Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2) 

## More Level 4 Resources

In addition to this page, we also have Level 1 Help (for the main game, in the book), Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 4: Help](https://github.com/CodaKids/Python1/wiki/Level-4:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 4: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-4:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Turtle Graphics. 

* **[Level 4: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-4:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 4: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-4:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game!

* **[Level 4: Rewards](https://github.com/CodaKids/Python1/wiki/Level-4:-Rewards)** - If you completed the Space Wars project that we talked about in the car, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Space Wars Award digital download, to show off your accomplishment!

## Level 5

After you're completely done with Level 5 (did you do Challenge 2?), then it's time to move on to Level 2! While you read through Level 2 in your book, you can check out the resources from WHO?, as he teaches you how to build the Creeper Chase program:

* [Level 5: Creeper Chase: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)

I'm sure you're an expert now at building a Space Wars game. After all, I taught you!

-- SideWinder