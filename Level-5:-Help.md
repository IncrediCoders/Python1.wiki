Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

You'll want to make sure that your Level 5 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#1-play-the-game)** -
1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!
1. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!
1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this game we will create...

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 5 program - Creeper Chase:

* [Creeper Chase for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21122&authkey=AKTGkJAcM8Un-7k)
* [Creeper Chase for Mac](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21121&authkey=AAGlN8MTJ5IELNc)
 
# 2. Glossary of Terms

Let's start with some definitions so that you understand all the words that I've been telling you during class:

1. **`from init import *`**: On Line 2, this code imports everything in the **init.py** file, which sets up the game and includes the features and functions that you'll use throughout this game.

2. **`def update(delta_time)`**: On Line 5, this function contains the code we want to run every time the game needs to be updated. It's where all the fun game logic happens! The function takes one parameter, **_`delta_time`_**, which represents the change in time since the last update. This helps us keep the animations in their proper places and helps keep the framerate running smoothly.

3. **`for` loop**: A **_`for`_** loop is something that runs the same block of code a specific number of times. It can use the variables from a list (or array), one at a time. Or it can also be used to do the same thing every time, without using a list/array. 

3. **`for event in pygame.event.get():`**: In this program, on Line 6, you will see **_`for event in pygame.event.get():`_**, which means the code block below it will run again each time an event happens. After each event is checked, the program finishes the loop and will run the next line of code that is outside of the **_`for`_** loop block.

4. **Function**: A group of code that you can call from another section of your code. You can pass parameters, which are variables, into your function.

5. **`pygame.event.get()`**: This function returns a list of all the events that have happened.

6. **`if event.type == pygame.QUIT`**: On Line 7, this **_`if`_** expression checks to see if the player has closed the window screen of the program (for example, the player clicks the X and quits the game).

7. **`stop()`**: On Line 8, this function stops the game and exits the program entirely.
 
8. **`elif`**: We use this on Line 9. This keyword comes from the combination of two other keywords: **_`else`_** and **_`if`_**, which you have seen before in previous levels. **_`elif`_** is used when you have more than one condition to check at the same time. You would start with an **_`if`_** statement (like we do on Line 7). Then, in the following blocks that are similar to an **_`if`_** condition, you would instead write **_`elif`_**. At the end of these conditions, you would still put an **_`else`_** statement for the very last code block (in case none of your **_`if`_** and **_`elif`_** statements are true).

8. **`elif key_down(event, " ")`** Line 9

8. **`(My.grounded or MY.level_num > 3)`**

8. **`My.player.velocity.y`**

8. **`My.grounded = FALSE`**

9. **`key_held_down(pygame.K_LEFT)`**: On Line 12, this function checks if the key for moving the character to the left is held down.

10. **`PLAYER_ACCEL`**: This is the player acceleration argument.

11. **`else`**: This function in this level is the block that controls the speed of the character's movement on the ground.

12. **`MY.player_health`**: This is the player's health and can be subtracted from or added to depending on certain actions.

13. **`key_held_down()`**: This function tells us whether a key is being held down. Just like `key_down()`, the key can be a letter key, number key, or special character key, but the difference is we are checking if the key is being pressed down for a longer period of time.

14. **MY.grounded **: This is false when Paul isn't touching a wall or the floor and true if he is touching the floor.

15. **`MY.paul_pain_right`**: his line of code displays Paul in his pain animation, facing to the right. (It gets reset to his normal pose right after this.) 

16. **Velocity**: This is the speed that something is moving. In this level, it's the speed that Paul is moving. When the velocity gets lower, Paul slows down.

17. **State**: Everything that the computer knows about the variables and objects in your game, at a specific point in time.

18. **Register**: This is the act of informing the computer about a state. "Registering" stores collected data in a state for later use.

19. **Modules**: This is a set of standardized parts or independent units that can be used to construct a more complex structure. Think of it as the collection of tools and equipment that you need to build a house. You just need to assemble it yourself using those tools.

20. **`Manager.run()`**: This is the function that actually runs the game on your computer after all the code logic has been completed.

# 3. Advice on Writing the Code

# 3. Advice on Writing the Code
This section provides you hints on how to write your own code!

First, we'll go back over the code that you copied from the book. 

On Line 34, you want to write the code for Player 2 to rotate the Nocturn ship counterclockwise (to the left). This line checks if Player 2 presses and holds the left arrow on the keyboard:

`if key_held_down(pygame.K_LEFT):`

Be sure to include the colon at the end of the line!

On Line 35, indent to the right (so that the line is part of the `if` block). Then, copy this line of code, which rotates the ship: 

`MY.player2.add_rotation(ship_rotate * delta_time)`

On Line 36, match the indentation from Line 34 to exit the first `if` block. This line is similar to Line 34 where you want to write the code for Player 2 to rotate the Nocturn ship, except this time, you want to rotate it clockwise (to the right). Also, different from Line 34, you want to use an `elif` statement since there is already an "if" statement on Line 34. This line checks if Player 2 presses and holds the right arrow on the keyboard:

`elif key_held_down(pygame.K_RIGHT):`

Once again, do not forget the colon!

On Line 37, indent to the right so that this line lines up with Line 35. Then, the code for this line is almost the same as Line 35, except since the ship is being rotated the opposite way, there needs to be a `-` next to the `ship_rotate` variable (to make it negative):

`MY.player2.add_rotation(-ship_rotate * delta_time)`

On Line 38, leave the line blank so it separates the code for rotating the ship, and moving the ship.

On Line 39, a comment explains the goal of the next few lines which is to move the ship forwards and backwards:

`#Moves the Player 2 ship forward and backward`

On Line 40, a comment shows you where to write the code for moving the ship which is on the next four lines (Lines 41-44):

`#TODO: Write the code here to move the Player 2 ship`

On Line 41, you start writing the code to move the Nocturn ship forward. This line checks to see if Player 2 pressed the up arrow on the keyboard:

`if key_held_down(pygame.K_UP):`

Once again, do not forget the colon at the end of the line!

On Line 42, indent this code to the right, so that it lines up with Line 37. Using the ship's acceleration and maximum speed, this is how you write the code to move the ship forward:

`MY.player2.add_velocity(MY.player2.rotation, ship_accel, ship_max_speed)`

On Line 43, this is where you write the code to move the Nocturn ship backward. This line checks to see if Player 2 pressed the down arrow on the keyboard: 

`elif key_held_down(pygame.K_DOWN):`

Remember to include the colon!

On Line 44, indent this code to the right, so that it lines up with Line 42. The difference between moving the ship forward (Line 42) and moving it backward is the ship's acceleration, so to represent the opposite (negative acceleration), put a `-` next to the  `ship_accel` variable. Using the ship's acceleration and maximum speed, this is how you write the code to move the ship backward:

`MY.player2.add_velocity(MY.player2.rotation, -ship_accel, ship_max_speed)`

# 4. The Final Code

I included a solution file for Level 5: Creeper Chase. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Creeper Chase Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level5/CreeperChase_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1):** In this challenge, you are going to write code that will add a time limit for 45 seconds for each stage of the game.

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2):** In this challenge, you are going to add batteries to the game. Paul collects the batteries to regain his health.


## More Level 5 Resources

* **[Level 5: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-5:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 5: Rewards](https://github.com/CodaKids/Python1/wiki/Level-5:-Rewards)** - If you completed the Creeper Chase program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

* **[Level 5: Creeper Chase: All Online Articles](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)** - Return back to the main Level 5 page, with all our online resources!

## Level 6

After you're completely done with Level 5 (did you do the challenges?), then it's time to move on to Level 6! While you read through Level 6 in your book, you can check out the resources from Paul Python, as he teaches you how to build the Boss Battle program:

* [Level 6: Boss Battle - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-6:-Boss-Battle:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase!

-- 