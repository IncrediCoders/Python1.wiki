Let's begin your first challenge for Level 4!

You are going to add the sounds of the bullet for both Player 1 and Player 2 in the Space Wars game!

To find the Level 4 Challenge 1 code template, open the **Level 4** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [SpaceWarsChallenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level4/Challenges/Challenge1/SpaceWarsChallenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1#write-your-own-code)
* [Copy the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1#copy-the-code)

# Explaining the Code

On Line 1, you will see a comment, _`#Runs the Init.py file and imports the libraries`_, that describes what the next line of code will do which is importing the libraries and running the init.py file.

On Line 2, _`from init import *`_, initializes the program (init). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 4, you will see the comment, _`#The Update method checks for all the key presses and button clicks`_, that describes what the next line of code will do which is check for all key presses and button clicks.

On Line 5, _`def update(delta_time):`_, updates each time that a key is pressed or that a button clicks and it will continue to check throughout the program.

On Line 6, _`for event in pygame.event.get():`_, starts a for loop that runs for every event in the pygame file.

On Line 7, you will see the comment, _`#Checks if you click the Replay button to play again`_, which describes what the next line of code will do which is checking to see if the user clicked the replay event.

On Line 8, _`check_replay_click(event)`_, is the actual code that runs and it checks to see if the user clicked the replay button (replay_click).

On Line 9, you will see the comment, _`#Checks if you closed the window`_, which describes what the next line of code will do which is check to see if the user closed the window to the game.

On Line 10, _`if event.type == pygame.QUIT:`_, will check to see if the user closed the window, however, this line does not stop the program, it is just a check.

On Line 11, _`stop()`_, actually stops the program from running if the previous line's statement is true.

# Write Your Own Code

On Line 12, _`#Fires the two ships' weapons`_, will not run in the code, but it describes what the next lines of code will do which is fire the two ships' weapons.

On Line 13, _`elif key_down(event, pygame.K_SPACE):`_, this is a check to see if the space key has been pressed, if it has, then the indented code will be run below this line.

On Line 14, _`#TODO: add code to sound laser for Player 1`_, this is a description of what you will be doing on this line of code which is adding the code to fire the ships' bullets for Player 1. Think about what variables you can use to fire a bullet, and then think about what Player's ship you are doing this action for.

On Line X, you want write the code to add the laser sound for player one. In order to accomplish this, you want to look at the functions that you have and think about what objects are involved with this laser sound. For example, this laser sound is going to come from firing a bullet. Then, you want to make sure that you are only writing the code for player one on this line.

On Line 15, _`elif key_down(event, pygame.K_RETURN): `_, this is a check to see if the return key has been pressed, and if it has, then the following indented code will be run. 

On Line 16, you want to write out the code that fires the bullet for Player 2's ship. What from Line 14 needs to be changed to complete this?

On Line 16, _`fire_bullet(1)`_

On Line 17, _`elif key_down(event, pygame.K_RETURN):`_

On Line 18, _`#TODO: add code to sound laser for Player 2`_

On Line 19, you want to write the code for the sound of the laser for player two. Look back to what you wrote for Line 16, and using the same steps, figure out what part(s) are different that you are writing the code for player two. 

On Line 19,

On Line 20, _`fire_bullet(2)`_

**ARE WE DOING BOTH THE SOUND AND THE BULLET? OR JUST ONE?**

**IS THIS SOMETHING THAT WE GIVE TO THEM, OR DO THEY HAVE TO FIGURE IT OUT THEMSELVES?**

# Copy the Code

On Line 22, _`#Rotates the Player 1 ship`_     

On Line 23, _`if key_held_down(pygame.K_a):`_

On Line 24, _`MY.player1.add_rotation(ship_rotate * delta_time)`_

On Line 25, _`elif key_held_down(pygame.K_d):`_

On Line 26, _`MY.player1.add_rotation(-ship_rotate * delta_time)`_

On Line 28, _`#Moves the Player 1 ship forward and backward`_

On Line 29, _`if key_held_down(pygame.K_w):`_

On Line 30, _`MY.player1.add_velocity(MY.player1.rotation, ship_accel, ship_max_speed)`_

On Line 31, _`elif key_held_down(pygame.K_s):`_

On Line 32, _`MY.player1.add_velocity(MY.player1.rotation, -ship_accel, ship_max_speed)`_

On Line 34, _`#Rotates the Player 2 ship`_

On Line 35, _`if key_held_down(pygame.K_LEFT):`_

On Line 36, _`MY.player2.add_rotation(ship_rotate * delta_time)`_

On Line 37, _`elif key_held_down(pygame.K_RIGHT):`_

On Line 38, _`MY.player2.add_rotation(-ship_rotate * delta_time)`_

On Line 40, _`#Moves the Player 2 ship forward and backward`_

On Line 41, _`if key_held_down(pygame.K_UP):`_

On Line 42, _`MY.player2.add_velocity(MY.player2.rotation, ship_accel, ship_max_speed)`_

On Line 43, _`elif key_held_down(pygame.K_DOWN):`_

On Line 44, _`MY.player2.add_velocity(MY.player2.rotation, -ship_accel, ship_max_speed)`_

On Line 46, _`#Updates player objects on screen`_

On Line 47, _`update_players(delta_time)`_

On Line 49, _`#Checks if bullets have been fired and updates their behavior on screen`_

On Line 50, _`update_bullets(delta_time)`_

On Line 52, _`# Check win condition`_

On Line 53, _`check_win()`_

On Line 56, _`#states`_

On Line 57, _`Manager.register(sys.modules[__name__]) #The current file`_

On Line 58, _`Manager.register(GameOver)`_

On Line 60, _`#run the game!`_

On Line 61, _`Manager.run(SCREEN, WINDOW, BLACK)`_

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

* [Level 5: Creeper Chase: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-5:-CreeperChase:-All-Online-Resources)

I hope you had fun making this Space Wars program!

-- Mr. Mutt