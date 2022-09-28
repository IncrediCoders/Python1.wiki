Hello, Paul Python's posse! I'm your friendly teacher's aide, Intelli-Scents. This page is to help you, in case you get stuck with the instructions that I gave you, while you were hunting down Bayo Wolf and the Virobots! My text messages are all archived in the Python Adventures book, so please refer to that first. For this level, you're going to build a simulator to help Paul Python chase down the Cryptic Creeper!

You'll want to make sure that your Level 5 files are loaded in your editor, in Visual Studio Code or in Replit. If you have any problems, please read the instructions at [Set up the files](https://github.com/CodaKids/Python1/wiki/Set-up-the-files) and [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#1-play-the-game)** - Download the Creeper Chase game and play it, to see what it's like before you code the game. I mentioned in my text messages that this is a simulator to help Paul practice as he chases down the Cryptic Creeper!
1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!
1. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!
1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this Creeper Chase game, you can run the game to see what the finished game looks like before you build it (or while you're building it). You can see the full instructions on how to download and run the game at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games). 

In this game we will create a simulator to help Paul track down the Cryptic Creeper. Paul will need to chase the Creeper through the portals and across the planets of Lavash and Foodera. This simulator will show Paul how to navigate the terrain and how to use his jetpack to jump and float down to the ground (for the first three levels), and then how to fly in levels 4-6!

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here is the download to run the Level 5 program - Creeper Chase:

* [Creeper Chase for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21145&authkey=ADjlAQ2NYyFzusM)

Here are the instructions on how to play the Level 5 game: [Level 5 Instructions](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games#level-5-creeper-chase)
 
# 2. Glossary of Terms

Let's start with some definitions so that you understand all the words that I've been telling you during class. These help define and explain the code and terms that I used in our text conversations (which can be found in the book):

1. **State**: In this game, we're going to update the state of Paul's health, movement, and location. The state includes everything that the computer knows about the variables and the objects in your game, at a specific point in time.

1. **`from init import *`**: On Line 2, this code imports everything in the **init.py** file, which sets up the game and includes the features and functions that you'll use throughout this game.

2. **`def update(delta_time)`**: On Line 5, this function contains the code that we want to run every time the game needs to be updated. It's where all the fun game logic happens! The function takes one parameter, **_`delta_time`_**, which represents the change in time since the last update. This helps us keep the animations in their proper places and helps keep the framerate running smoothly.

3. **`for` loop**: A **_`for`_** loop is something that runs the same block of code a specific number of times. We first use the **_`for`_** loop on Line 6. It can use the variables from a list (also called an array), one at a time. Or it can also be used to do the same thing every time, without using a list/array. 

3. **`for event in pygame.event.get():`**: In this program, on Line 6, you will see **_`for event in pygame.event.get():`_**, which means the code block below it will run again each time an event happens. After each event is checked, the program finishes the loop and will run the next line of code that is outside of the **_`for`_** loop block.

4. **Function**: A group of code that you can call from anywhere in your code. You can pass parameters, which are variables, into your function.

5. **`pygame.event.get()`**: This function returns a list of all the events that have happened. This is still on Line 6.

5. **Event**: An event is any kind of input from the user. In this case, it's button presses to make the Paul Python character move and jump.

6. **`if event.type == pygame.QUIT`**: On Line 7, this **_`if`_** expression checks to see if the player has closed the window screen of the program (for example, the player clicks the X in the top-right corner of the window and quits the game).

7. **`stop()`**: On Line 8, this function stops the game and exits the program entirely. It runs if the player exits the window (based on the **_`if`_** statement on Line 7).
 
8. **`elif`**: We use this on Line 9. This keyword comes from the combination of two other keywords: **_`else`_** and **_`if`_**, which you have seen before in previous levels. **_`elif`_** is used when you have more than one condition to check at the same time. You would start with an **_`if`_** statement (like we do on Line 7). Then, in the following blocks that are similar to an **_`if`_** condition, you would instead write **_`elif`_**. At the end of these conditions, you would still use an **_`else`_** statement for the very last code block (in case none of your **_`if`_** and **_`elif`_** statements are true).

8. **`elif key_down(event, " ")`**: Also on Line 9, this statement checks if the player presses the spacebar. The quotes, with the blank space in it, tell the Python programming language that the spacebar was pressed.

8. **`(My.grounded or MY.level_num > 3)`**: At the end of Line 9, this statement checks if Paul is on the ground or if he's on level 4 or higher. If he's on the ground, then he can jump, by using his jetpack. If he's in the air, but he's on level 4 or higher, then he can use his jetpack to fly even higher.

8. **`My.player.velocity.y`**: On Line 10, this variable controls the speed that Paul is going up. (The _y_ axis is up and down.) The top of the window is 0 in the y-axis. Below the y-axis, the numbers are positive. So, we subtract from Paul's y-axis velocity to send him up. That's why the number is negative (-700)... it sends Paul up into the air!

8. **`MY.grounded = FALSE`**: On Line 11, this sets the **_`MY.grounded`_** variable to show that Paul is in the air. Later on, you'll check this variable to bring Paul back down, if he's in the air.

8. **_`jetpack_up_animation()`_**:  On Line 12, this function displays the jetpack animation.

8. **`key_held_down()`**: This function tells us whether a key is being held down. Just like `key_down()`, the key can be a letter key, number key, or special character key. The difference is we are checking if the key is being pressed down for a longer period of time.

9. **`key_held_down(pygame.K_LEFT)`**: On Line 13, this function checks if the left arrow key is held down.

9. **`MY.player.velocity.x`**: On Line 15, this variable tracks the speed Paul is moving to the left. Make sure you remove the hashtag symbol (pound sign) from the beginning of the line, so that the line runs. We refer to this as _uncommenting_.

9. **`max()`**: Also on Line 15, the **_`max()`_** function calculates whether the speed you're moving or your top speed is higher. It then sets the higher number to the **_`MY.player.velocity.x`_** variable.

10. **`PLAYER_ACCEL`**: This is the player acceleration argument. It tracks how fast your character moves to get to the max speed.

11. **`else`**: We're jumping down to Line 23. This **_`else`_** block runs if the player isn't holding down the right or left key.

14. **`MY.grounded`**: On Line 24, we run this **_`if`_** block, if Paul is touching the floor.

16. **`velocity`**: This is the speed that something is moving. In this level, it's the speed that Paul is moving. When the velocity gets lower, Paul slows down.

18. **`register()`**: This is the act of informing the computer about a state. "Registering" stores collected data in a state for later use. For our game, this is done on Lines 102-104.

20. **`Manager.run()`**: This is on our last line of the game, Line 107. This is the function that actually runs the game on your computer, after all the code logic has been completed. It initializes the screen, window, and the version of the game. (**`"MAIN"`** is the game you're making now. In Challenge 1 and Challenge 2, you'll make new versions of the game.)

# 3. Advice on Writing the Code

This section provides you hints on how to write your own code!

First, we'll go back over the code that you copied from the book. 

On Lines 5-16, the goal is to check for all possible key or button presses

An important new coding word to remember is _`elif `_which is used first on Line 13. This keyword comes from the combination of two other keywords: **_`else`_** and **_`if`_**, which you have seen before in previous levels. **_`elif`_** is used when you have more than one condition to check at the same time. You would start with an **_`if`_** statement (like we do on Line 7). Then, in the following blocks that are similar to an **_`if`_** condition, you would instead write **_`elif`_**. At the end of these conditions, you would still use an **_`else`_** statement for the very last code block (in case none of your **_`if`_** and **_`elif`_** statements are true).

_`check_replay_click(event)`_

This checks to see if the player has clicked the replay button

_`key_down(event, pygame.K_SPACE)`_

This checks to see if the player has pressed the space button or bar.

_`key_down(event, pygame.K_RETURN)`_

This checks to see if the player has pressed the return key.

The next part of the code has to do with rotating the player's ship which is on Lines 18-23:

_`MY.player1.add_rotation(ship_rotate * delta_time)`_

This line of code will rotate the ship for Player 1 in a clockwise direction. 

_`MY.player1.add_rotation(-ship_rotate * delta_time)`_

Then this code above will rotate that same ship for Player 1 in a counter-clockwise direction.

It is important to note the _`if`_ and _`elif`_ before each of these lines of code:

_`if key_held_down(pygame.K_a):`_

Going back to the first set of lines with key pressing, this line is checking for the "a" button to be pressed and when it is, it will run the code below it that is indented which in this case is _`MY.player1.add_rotation(ship_rotate * delta_time)`_ as seen earlier which rotates the ship clockwise.

_`elif key_held_down(pygame.K_d):`_

This line is checking for the "d" button to be pressed and when it is, it will run the code below it that is indented which in this case, as seen above, is _`MY.player1.add_rotation(-ship_rotate * delta_time)`_

Then next part, on Lines 25-30, you are shown how to move the ship for Player 1 forward and then you solve for how to move it backwards:

To move it forward, the if statement will be as follows:

_`if key_held_down(pygame.K_w):`_
    _`MY.player1.add_velocity(MY.player1.rotation, ship_accel, ship_max_speed)`_

This follows the same format as rotating the ship, except for moving the ship, you check to see if the player has pressed the w button to run the code below it.

To move it back, you follow similar steps to the rotation as well. Look at the differences between the code that actually rotates the ship either direction, notice that there is a negative sign next to ship rotate. 

To solve:

What key (instead of w) needs to be pressed in order to move the ship backwards. Also think will this also be an if statement, or is there another term that should be used here (look back at the rotation code).

The indented part should mostly be the same, however, what value should be changed to make the ship go backwards?

Next, on Lines 32-42, you are writing the code to rotate and move the ship for Player 2,

The first thing that is important to know is that the key presses that you will need are LEFT, RIGHT, UP, and DOWN.

Look back at the code for Player 1 and it is going to be almost the same, just with different key presses for the different directions since it would not make sense to have Player 1 and Player 2 press the same buttons to move and rotate.

Here is the code for Player 2 rotating clockwise, then use the same format and code (with the different key presses) for the rest of Player 2's movement:

_`if key_held_down(pygame.K_LEFT):`_
    _`MY.player2.add_rotation(ship_rotate * delta_time)`_

This is the end of the code for each Player's movement!

_`update_players(delta_time)`_

This code will update the player's object on the screen

_`update_bullets(delta_time)`_

This code checks if bullets have been fired and updates their behavior on screen

_`check_win()`_

This code checks the win condition

_`Manager.register(sys.modules[__name__]) # The current file`_
_`Manager.register(GameOver)`_

These two lines of code are registering the states

_`Manager.run(SCREEN, WINDOW, BLACK, "LEVEL4")`_

And finally this line runs the actual game in its own window


# 4. The Final Code

I included a solution file for Level 5: Creeper Chase. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Creeper Chase Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level5/CreeperChase_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1):** In this challenge, you are going to write code that will add a time limit for 45 seconds for each stage of the game.

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2):** In this challenge, you are going to add batteries to the game. Paul collects the batteries to regain his health.

3. **[Bonus Challenge](https://github.com/CodaKids/Python1/wiki/Level-5:-Bonus-Challenge):** In this extra challenge, you'll see how to make your own levels for Paul to run and jump (and fly) through! Practice your game design skills!

## More Level 5 Resources

* **[Level 5: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-5:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 5: Rewards](https://github.com/CodaKids/Python1/wiki/Level-5:-Rewards)** - If you completed the Creeper Chase program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

* **[Level 5: Creeper Chase: All Online Articles](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)** - Return back to the main Level 5 page, with all our online resources!

## Level 6

After you're completely done with Level 5 (did you do the challenges?), then it's time to move on to Level 6! While you read through Level 6 in your book, you can check out the resources from Paul Python, as he teaches you how to build the Boss Battle program:

* [Level 6: Boss Battle - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-6:-Boss-Battle:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase!

-- 