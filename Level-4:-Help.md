Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

You'll want to make sure that your Level 4 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-4:-Help#1-play-the-game)** - To see how the final version of space wars program looks like (after you go through the instructions), run the [Space Wars](https://github.com/CodaKids/Python1/blob/master/Level4/SpaceWars.py) program.
1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-4:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!
1. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!
1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-4:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this game we will create...

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 4 program - Class Introductions:

* [Space Wars for Windows]()
* [Space Wars for Mac]()
 
# 2. Glossary of Terms

Let's start with some definitions so that you know what all the words mean, that I've been telling you during class:

1. **from init import**: This code imports the **init.py** file, which sets up the game and includes game features and functions that you'll use throughout this game.

1. **def update**: The format of this line of code will usually have a parentheses after it looking like _`def update()`_. This function updates whatever is inside of the parentheses. For example, on Line 5, you will find _`def update(delta_time)`_, which updates the delta time.

1. **delta_time**: [Ed to explain this parameter better.]

1. **for loop**: A for loop is something that runs the code within it as many times as the statement inside of the for loop is true. In this program, you will see _`for event in pygame.event.get():`_, which means while the statement `event in pygame.event.get()` is true, the code below it will run. When it is not true, then the program will run the next line of code that is outside of the for loop code.

1. **Event**: When the player interacts with the computer, like pressing a key on the keyboard or clicking a mouse. For example, if you pressed the Down Arrow on the keyboard, that would send an event to your game, for your game to decide what to do when the player presses that key. In this case, the ship moves down. Similarly, when the player click the mouse, the location of the mouse click on the screen is sent to the game to determine what to do. For example, if your mouse cursor is over a button, then that event is sent to your game, which then registers the click as pressing the button.

1. **pygame.event.get()**: This command gets all of the information for the space wars game to work including the commands for firing the bullets, and the sounds it makes as well as the bullets themselves, and the ships.

1. **if event.type == pygame.QUIT**: This is a command checking to see if the player has closed the window screen of the program, and if they have to run the following indented code which in this case is _`stop()`_ which I will explain as the next definition.

1. **stop()**: This command stops the program completely, and in this program, this will be done if the player closes the window to the program itself.
 
2. **elif**: This is a combination of two words: "else" and "if". There also exists "if statements" as well as "else statements" that you have seen before in previous levels. "Elif" is used when you have more than two conditions. You would start with an "if statement" and then every subsequent statement that is similar to an "if statement" you would instead but "elif" and then the last statement you would still put an "else statement."

3. **Mouse Down**: This is a command that can be checked and it is something that the user will do. "Mouse down" is true when the user clicks their mouse button implying that they have selected one of the options in the program.
4. **Mouse Up**: This is a command that can be checked and it is something that the user will do. "Mouse up" is true when the user releases the mouse and it is no longer being pressed which implies a final selection of the option that they chose when the user's mouse was down.
5. **Key Down**: This is similar to "mouse up" and "mouse down" except for keys (letter keys, number keys, special character keys, etc...). This is also something that can be checked but once it is pressed, the selection is automatically made, so there is no option or need for "key up."

5. **K_SPACE**: This is a variable that represents the space (SPACE) key (K) and in this program will most often be inside of the parentheses for this line of code - _`key_held_down()`_.

5. **fire_bullet()**: This is a call to run the code that fires the bullet, in the parentheses for this program, you will be putting in a "1" or a "2" representing firing Player 1's bullet or Player 2's bullet.

5. **K_RETURN**: This is a variable that represents the return (RETURN) key (K) and in this program will most often be inside of the parentheses for this line of code - _`key_held_down()`_.

5. **key_held_down()*: This is a command that checks to see if the key variable inside of the parentheses has been pressed, if it has, then it will run the indented code below it. 

6. **Rotation**: This is the act of turning an object. In this level you are "rotating" a ship which means that you are turning it on its axis, not moving it in any direction, just turning it in one direction or the other.

6. **-ship_rotate**: This is a variable that represents turning the ship the number of degrees it is set to. However, since there is a "-" before the variable, it will rotate the opposite direction, but still the same amount.

7. **Velocity**: This is the speed of something, in this level the speed of the ship. The higher the velocity of something is, the faster it goes, no matter what direction it is travelling in.
8. **State**: Everything that the computer remembers about the variables and the objects in your game, at one point in time.
8. **Register**: This is similar to the state, in that "registering" stores the data that the state collects for later use.
9. **Modules**: This is a set of standardized parts or independent units that can be used to construct a more complex structure think of it like building a house, it is the tools and equipment that you need to build a house, you just need to assemble it yourself using those tools.
10. **Manager.run**: This is a function that allows you to run the code and test the code as you are building it so that you make sure it works along the way.

# 3. Advice on Writing the Code
This section provides you hints on how to write your own code!

First, we'll go back over the code that you copied from the book. 

On Line 34, you want to write the code for Player 2 to rotate the Nocturn ship counterclockwise (to the left). This line checks if Player 2 presses and holds the left arrow on the keyboard:

> `if key_held_down(pygame.K_LEFT):`

Be sure to include the colon at the end of the line!

On Line 35, indent to the right (so that the line is seen by Python as part of the _'if'_ statement). Then, copy this line of code, which rotates the ship: 

> `MY.player2.add_rotation(ship_rotate * delta_time)`

On Line 36, match the indentation from Line 34. This line is similar to Line 34 where you want to write the code for Player 2 to rotate the Nocturn ship, except this time, you want to rotate it clockwise (to the right). Also, different from Line 34, you want to use an "else-if" statement since there is already an "if" statement on Line 34. This line checks if Player 2 presses and holds the right arrow on the keyboard:

> `elif key_held_down(pygame.K_RIGHT):`

Once again, do not forget the colon!

On Line 37, indent to the right so that this line lines up with Line 35. Then, the code for this line is almost the same as Line 35, except since the ship is being rotated the opposite way, there needs to be a "-" next to the "ship_rotate" variable:

> `MY.player2.add_rotation(-ship_rotate * delta_time)`

On Line 38, leave this line blank so it separates the code for rotating the ship, and moving the ship.

On Line 39, you are told the goal of the next few lines which is to move the ship forwards and backwards:

> `#Moves the Player 2 ship forward and backward`

On Line 40, you are shown where to write the code for moving the ship which is on the next four lines (Lines 41, 42, 43 and Line 44):

> `#TODO: Write the code here to move the Player 2 ship`

On Line 41, this is where you start writing the code to move the Nocturn ship forward. This line checks to see if Player 2 pressed the up arrow on the keyboard:

> `if key_held_down(pygame.K_UP):`

Once again, do not forget the colon at the end of the line!

On Line 42, indent this code to the right, so that it lines up with Line 37. Using the ship's acceleration and maximum speed, this is how you write the code to move the ship forward:

> `MY.player2.add_velocity(MY.player2.rotation, ship_accel, ship_max_speed)`

On Line 43, this is where you write the code to move the Nocturn ship backward. This line checks to see if Player 2 pressed the down arrow on the keyboard: 

> `elif key_held_down(pygame.K_DOWN):`

Remember to include the colon!

On Line 44, indent this code to the right, so that it lines up with Line 42. The difference between moving the ship forward (Line 42) and moving it backward is the ship's acceleration, so to represent the opposite, put a "-" next to the variable "ship_accel." Using the ship's acceleration and maximum speed, this is how you write the code to move the ship backward:

> `MY.player2.add_velocity(MY.player2.rotation, -ship_accel, ship_max_speed)`






# 4. The Final Code

I included a solution file for Level 4: Space Wars. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Space Wars Solution file](https://github.com/CodaKids/Python1/blob/master/Solutions/Level4/SpaceWars_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to add to your Space Wars program and learn more! When you're done, you can move on to Level 5, the Creeper Chase!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-1):** In this challenge, you are going to write more code on the SpaceWars.py file!

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-4:-Challenge-2):** In this challenge, you are going to write code that will allow two players to play the Space Wars game together!


## More Level 4 Resources

In addition to this Help page and the instructions for our Level 4 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 4: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-4:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating the Space Wars program. 

* **[Level 4: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-4:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 4: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-4:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 4: Rewards](https://github.com/CodaKids/Python1/wiki/Level-4:-Rewards)** - If you completed the Space Wars project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

## Level 5

After you're completely done with Level 4 (did you do the challenges?), then it's time to move on to Level 5! While you read through Level 5 in your book, you can check out the resources from **WHO**, as they teach you how to build the Creeper Chase program:

* [Level 5: Creeper Chase - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)

I hope you had fun learning about space wars!

-- Side Winder