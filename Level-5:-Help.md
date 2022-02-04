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

1. **`from init import *`**: This code imports everything in the **init.py** file, which sets up the game and includes game features and functions that you'll use throughout this game.

2. **`def update(delta_time)`**: This function contains the code we want to run every time the game needs to be updated. It's where all the fun game logic happens! The function takes one parameter, `delta_time`, which represents the change in time since the last update. This helps us keep the animations in their proper places and helps keep the framerate running smoothly.

3. **`for` loop**: A `for` loop is something that runs the same block of code a specific number of times, using the elements of a list in order.  In this program, you will see _`for event in pygame.event.get():`_, which means the code block below it will run again each time for every element in the list from `pygame.event.get()`. When the list is completed, the program will run the next line of code that is outside of the `for` loop block.

4. **Function**: A group of code that you can call from another section of your code. You can pass variables, which are parameters, into your function.

5. **`pygame.event.get()`**: This function returns a list of all the events that have been sent to the game.

6. **`if event.type == pygame.QUIT`**: This `if` expression checks to see if the player has closed the window screen of the program (for example, the player quit the game).

7. **`stop()`**: This function stops the game and exits the program entirely.
 
8. **`elif`**: This keyword comes from the combination of two other keywords: `else` and `if`, which you have seen before in previous levels. `elif` is used when you have more than one condition to check at the same time. You would start with an `if` statement, and then in every subsequent block that is similar to an `if` condition, you would instead write `elif`. At the end of these conditions, you would still put an `else` statement for the very last code block.

9. **`key_held_down(pygame.K_LEFT)`**: This function checks if the key for moving the character to the left is held down.

10. **`PLAYER_ACCEL`**: This is the player acceleration argument.

11. **`else`**: This function in this level is the block that controls the speed of the character's movement on the ground.

12. **`MY.player_health`**: This is the player's health and can be subtracted from or added to depending on certain actions.

13. **`key_held_down()`**: This function tells us whether a key is being held down. Just like `key_down()`, the key can be a letter key, number key, or special character key, but the difference is we are checking if the key is being pressed down for a longer period of time.

14. **MY.grounded **: This is false when Paul isn't touching a wall or the floor and true if he is touching the floor.

15. **`MY.paul_pain_right`**: his line of code displays Paul in his pain animation, facing to the right. (It gets reset to his normal pose right after this.) 

16. **Velocity**: This is the speed of something. In this level, it's the speed of the ship. The higher the velocity of something is, the faster it goes, no matter what direction it is traveling in.

17. **State**: Everything that the computer knows about the variables and objects in your game, at a specific point in time.

18. **Register**: This is the act of informing the computer about a state. "Registering" stores collected data in a state for later use.

19. **Modules**: This is a set of standardized parts or independent units that can be used to construct a more complex structure. Think of it as the collection of tools and equipment that you need to build a house. You just need to assemble it yourself using those tools.

20. **`Manager.run()`**: This is the function that actually runs the game on your computer after all the code logic has been completed.

# 3. Advice on Writing the Code

# 4. The Final Code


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