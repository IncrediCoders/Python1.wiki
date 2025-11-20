
![SW_avatar2](https://github.com/CodaKids/Python1/assets/127263132/2012f23a-876e-485a-9202-915795638335)

_**SideWinder** added this page on June 6, 2025_

<br>

Let's begin your second challenge for Level 4!

You are going to write code that will add asteroids to the game. You can even hide behind the asteroids and use them as a shield!!

To find the Level 4 Challenge 2 code template, open the **Level 4** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [SpaceWarsChallenge2.py](https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Level4/Challenges/Challenge2/SpaceWars_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2#write-your-own-code)
* [Bonus Challenge: Customizing the Laser Sounds](https://github.com/IncrediCoders/Python1/wiki/Level-4:-Challenge-2#bonus-challenge-customizing-the-laser-sounds)

# Explaining the Code

On Line 1, you will see the comment, _`#Runs the init.py file and imports the libraries`_. This tells you what Line 2 does.

On Line 2, _`from init import *`_, initializes the program with the **init.py** file. This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. It also imports a few different modules into the program, including _`pygame`_, _`sys`_, _`match`_, _`time`_, _`random`_, _`path`_, and _`os`_. It sets the global color valuables and the global variables (like the direction variables). It also creates a framework for the general classes and functions that the game uses.

This Line 2 statement allows you to use all the code in that file, for the rest of your program.

**NEW CODE**: On Line 4, you'll find the code definition, _`def update_asteroids(delta_time):`_ Line 5 explains with the comment, _`#TODO: Write code to update the position of the asteroids in the game window`_. You're going to write this block of code (Lines 6-13) to define the _`update_asteroids()`_ function. You'll use the _`delta_time`_ argument to update the position of the asteroids in your game window. See the next section, "Write Your Own Code", for guidance.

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

Line 29 is almost the exact same as Line 25. The code pygame.mixer.music.load("Solutions/Level4/Challenges/Assets/LaserShoot2.wav") loads the **LaserShoot2.wav** file for Player 2's attack. The only difference is the file name. The two files sound the same, but we kept them separate for a reason. You can skip ahead to the "Bonus Challenge" section below, for a little challenge for you to come up with your own projectile sounds!

On Line 30, _`pygame.mixer.music.play()`_ plays the sound that the program loaded. This is the exact same line of code as on Line 26.

On Line 31, _`fire_bullet(2)`_ fires the projectile for Player 2.

On Line 33, _`#Rotates the Player 1 ship`_ explains that Lines 34-37 are going to rotate the Player 1 ship, both clockwise and counter clockwise!

On Line 34, _`if key_held_down(pygame.K_a):`_ checks to see if the A button has been pressed. If it has, then the game runs the indented code on Line 35.

On Line 35, _`MY.player1.add_rotation(ship_rotate * delta_time)`_ rotates Player 1's ship counter-clockwise.

On Line 36, _`elif key_held_down(pygame.K_d):`_ checks to see if the D key has been pressed. If it has, then the game runs the indented code on Line 37.

On Line 37, _`MY.player1.add_rotation(-ship_rotate * delta_time)`_ rotates Player 1's ships clockwise, since there is a _`-`_ symbol before the _`ship_rotate`_ variable.

On Line 39, you'll see the code comment, _`#Moves the Player 1 ship forward and backward`_. This comment explains that Lines 40-43 move Player 1's ship forward (with the W key) and backward (with the S key).

On Line 40, _`if key_held_down(pygame.K_w):`_ checks to see if the W key has been pressed. If it has, the program runs Line 41.

On Line 41, _`MY.player1.add_velocity(MY.player1.rotation, ship_accel, ship_max_speed)`_ moves Player 1's ship forward, using the acceleration and maximum speed variables.

On Line 42, _`elif key_held_down(pygame.K_s):`_ checks to see if the S key has been pressed. If it has, then Line 43 runs.

On Line 43, _`MY.player1.add_velocity(MY.player1.rotation, -ship_accel, ship_max_speed)`_ moves Player 1's ship backward, since there is a _`-`_ symbol before the _`ship_accel`_ variable.

On Line 45, the code comment _`#Rotates the Player 2 ship`_ explains that Lines 46-49 will rotate Player 2's Nocturn ship counterclockwise (to the left) and clockwise (to the right).

On Line 46, _`if key_held_down(pygame.K_LEFT):`_ checks if Player 2 presses and holds the left arrow on the keyboard. If so, Line 47 runs.

On Line 47, _`MY.player2.add_rotation(ship_rotate * delta_time)`_ rotates Player 2's ship counter-clockwise. When we write code in an _`if`_ block like this, we always make sure to indent to the right (so that the line is seen by Python as part of the _'if'_ block).

On Line 48, _`elif key_held_down(pygame.K_RIGHT):`_ checks if Player 2 presses and holds the right arrow on the keyboard. If so, the indented code on Line 49 runs.

On Line 49, _`MY.player2.add_rotation(-ship_rotate * delta_time)`_ rotates Player 2's ship clockwise, since there is a _`-`_ symbol before the _`ship_rotate`_ variable.

On Line 51, the comment _`#Moves the Player 2 ship forward and backward`_, describes that Lines 52-55 move Player 2's ship forward (with the Up arrow) and backward (with the Down arrow).

On Line 52, _`if key_held_down(pygame.K_UP):`_ checks to see if the Up arrow on the keyboard is being pressed by Player 2. If so, the program runs the following indented code that's on Line 53.

On Line 53, _`MY.player2.add_velocity(MY.player2.rotation, ship_accel, ship_max_speed)`_ moves the Player 2 ship forward. Again, this happens because the player presses the Up arrow, which Line 52 checks for.

On Line 54, _`elif key_held_down(pygame.K_DOWN):`_ checks to see if Player 2 is pressing the down arrow on the keyboard. If so, the game runs the indented code on Line 55.

On Line 55, _`MY.player2.add_velocity(MY.player2.rotation, -ship_accel, ship_max_speed)`_ runs, since the Down arrow is being pressed by Player 2. This line moves Player 2's ship backwards, since there is a _`-`_ symbol before the _`ship_accel`_ variable.

On Line 57, you'll find the code comment, _`#Updates player objects on screen`_. 

On Line 58, _`update_players(delta_time)`_ updates the player objects (the ships) on the screen.

On Line 60, you'll see the comment, _`#Checks if bullets have been fired and updates their behavior on screen`_. This tells you what Line 61 does. It's helpful to write comments in your code like this, so that other programmers can understand what you're doing!

On Line 61, _`update_bullets(delta_time)`_ checks if the bullets have been fired and updates the behavior of those bullets.

**NEW CODE**: On Line 63, you'll see the code comment, _`#TODO: Call the method that updates the position of the asteroids in the game window`_. Since this is related to the new asteroids feature that we added into the game for Challenge 2, you're going to write a new line of code on Line 64. See the next section, "Write Your Own Code", for guidance.

On Line 66, _`# Checks win condition`_ describes Line 67. It's going to show you which of the players won the game.

On Line 67, _`check_win()`_ displays who won based on the win condition.

On Line 70, _`#Registers the states`_ describes Lines 71-72.

On Line 71, _`Manager.register(sys.modules[__name__]) # The current file`_ registers the current file and the main game state.

On Line 72, _`Manager.register(GameOver)`_ registers the end screen when the game is over.

On Line 66, _`Manager.register(GameOver)`_, this is the code that tells the program that the game is over, and to restart the program which is what Lines 68 and 69 will do.

On Line 74, _`# Runs the game`_ is a commented-out line that describes Line 74. 

On Line 75, _`Manager.run(SCREEN, WINDOW, BLACK, "CHALLENGE2")`_ resets the game back to beginning of the program, allowing the players to play Challenge 2 again.

# Write Your Own Code

First, you're going to write the new code for Lines 6-13. See the code comment on Line 5, _`#TODO: Write code to update the position of the asteroids in the game window`_. You're adding the asteroids to the game for Challenge 2! The players are stopped by these asteroids, and they can hide behind the asteroids, to block the projectile attacks from the other player. They can't destroy or take damage from the asteroids. 

On Line 6, you're going to start with a _`for`_ statement. _**Type in the code**_, _`for asteroid in MY.asteroids:`_ This _`for`_ statement runs the _`for`_ block loop for each asteroid. The _`for`_ block (Lines 6-13) makes sure the asteroids are on the screen (wrapping to the other side), and it checks to see if the players run into the asteroids.

On Line 7, you'll see the comment, _`# Updates the state of each asteroid`_. This comment explains to the developer what the next lines of code do. Comments like these help developers understand the logic used in your code files.

On Line 8, make sure the code is indented at the same level as Line 7 (so that it runs as part of the _`for`_ block that starts on Line 6).  _**Type in**_ the _`asteroid.update()`_ function. Inside the parentheses, _**type in**_ the _`delta_time`_ variable as the argument for the function. This function checks all the events that happen with each asteroid (such as movement and collisions) and makes sure the asteroid is displayed correctly.

On Line 9, at the same indentation level, _**type in**_ the _`screen_wrap()`_ function. _**Type in the arguments**_ _`asteroid`_ and _`My.window`_ in the parentheses. _**Add a comma after the asteroid variable**_, to separate the two arguments. In this argument, the _`screen_wrap()`_ function moves the asteroid to the other side of the screen when it goes off screen.

On Line 10, _**write an _`if`_ statement**_ that just checks if the _`My.player1.collides_with()`_ function is true. After you write the if keyword, _**add a space**_, and then _**type in the function**_. Inside the parentheses, _**type in**_ the _`asteroid`_ variable as the argument. After the end parenthesis, _**type in**_ the _`:`_ colon symbol. This if statement checks to see if Player 1 flies into the asteroid. If so, then the function returns True to the program, and the program runs Line 11.

On Line 11, _**type in**_ the _`My.player1.velocity`_ variable. Then, _**add a space**_, _**type in**_ the _`=`_ symbol, and _**add another space**_. Next, _**type in**_ the _`pygame.math.Vector2()`_ function. _**Add the arguments**_ _`0, 0`_ in the parentheses. As I mentioned, this line only runs if Line 10 is true, which means that Player 1 ran into the asteroid. This line of code stops the Player 1 ship from moving. The _`pygame.math.Vector2(0, 0)`_ code on the right of the _`=`_ symbol, is going to change the Player 1's ship movement to 0 in both the X and Y axes. This value is then set into the _`MY.player1.velocity`_ variable to the left of the _`=`_ symbol, so that the ship stops moving. 

On Line 12, _**write the code that checks if Player 2 collided with the asteroid**_. This is the same code as Line 10 (which checks if the Player 1 ship ran into the asteroid), but you'll replace the _`1`_ with a _`2`_ instead. So, the function is _`MY.player2.collides_with()`_ instead. Both functions use the same _`asteroid`_ variable as the argument (inside the parentheses). Just like Line 10, if this function is true, then the lines in the _`if`_ block run. In this case, if Line 12 is true, then Line 13 runs.

On Line 13, _**write the code that stops the Player 2 ship from moving**_. This is the same code as Line 11 (which stops the Player 1 ship from moving), but you'll replace the _`1`_ with a _`2`_ instead. So, the variable on the left is _`MY.player2.velocity`_ instead. This line only runs if Line 12 is true, which means that Player 2 ran into the asteroid. This line of code stops the Player 2 ship from moving. The _`pygame.math.Vector2(0, 0)`_ code on the right of the _`=`_ symbol, is going to change the Player 2's ship movement to 0 in both the X and Y axes. This value is then set into the _`MY.player2.velocity`_ variable to the left of the _`=`_ symbol, so that the ship stops moving. 

Next, you're going to go down to Line 64. On Line 64, make sure you're aligned at the same indentation level as the comment on Line 63. Then, _**type in**_ the _`update_asteroids()`_ function. In the parentheses, _**type in**_ the _`delta_time`_ variable as the argument. Just like Line 58 updates the player ships on the screen (with each movement) and Line 61 updates the projectiles on the screen, Line 64 updates the asteroids on the screen, also after each movement and collision.

You did it! You have successfully added asteroids to the Space Wars game! Try it out, and note how the game is different. Now you get stopped by the asteroids. You can use asteroids as shields (to block the other player's projectiles, or you can even use an asteroid to slow down if you're going fast! 

Also, the game has the sounds you added in Challenge 1, so you might be surprised by the sounds if your volume is turned up. 

# The Final Code

I included a solution file for Level 4, Challenge 2. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Space Wars Challenge 2 - Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level4/SpaceWarsChallenge2_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Bonus Challenge: Customizing the Laser Sounds

We have yet another challenge for you! This is just to play with the code a little to get familiar with it and to see how you can make the game your own!

We mentioned earlier that we load the sound file on Line 25 (for Player 1's attack) and Line 29 (for Player 2's attack). The sound files (_`LaserShoot1.wav`_ and _`LaserShoot2.wav`_ are actually two copies of the same file! 

Your challenge is to: 
1. Look online and see if you can find a sound file that you like better for each of the ships (the Monarch and the Nocturn). _**Download the files**_.
2. If the files are both WAV files, then in the **Level4/Challenges/Challenge2/Assets** folder (on your computer), _**rename your new sound files**_ to "LaserShoot1.wav" (for Player 1's attack sound) and "LaserShoot2.wav" (for Player 2's attack sound). 
3. _**Add the new sound files**_ to the **Assets** folder and save over the other files. (You can find the original files on GitHub still, if you want them back.) 
4. Then, _**run the game**_ and listen to your new sounds!

Or, if they aren't WAV files (or if you don't want to save over them), then: 
1. _**Save the audio files**_ in the **Assets** folder, using whatever file name you want. 
2. Then _**update the name of the files in your code**_. 
   * Update the name of the Player 1 sound file on Line 25. Replace _`LaserShoot1.wav`_ with the name of your sound file. 
   * Update the name of the Player 2 sound file on Line 29. Replace _`LaserShoot2.wav`_ with the name of your sound file.
   * Make sure the code still includes the quotes and parentheses as part of the argument in the function.
3. Then _**run the code**_ and listen to your new sounds!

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