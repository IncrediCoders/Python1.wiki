Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

You'll want to make sure that your Level 6 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#1-play-the-game)** - To see how the final version of the boss battle program looks like (after you go through the instructions), run the [Boss Battle](https://github.com/CodaKids/Python1/blob/master/Level6/BossBattle.py) program.

1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!

1. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!

1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this game it's up to you two to help build this Boss Battle simulator. Paul is off fighting some Virobots, and he's going to need the simulator done in order to understand how he can defeat the Cryptic Creeper. And I'm not sure where SideWinder has slithered off to.

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 6 program - Boss Battle:

* [Boss Battle for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21118&authkey=AE3dq4Op2DCBxWs)
* [Boss Battle for Mac](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21116&authkey=AHzWO8xlVkFwqgA)

# 2. Glossary of Terms

Let's start with some definitions so that you know what all the words mean, that I've been telling you during class:

1. **`from init import`**: On Line 2, we import the **init.py** file, which sets up the game and includes the features and functions that you'll use throughout this game.

2. **`def update()`**: The format of this function will usually have parentheses after it, so that it looks like _`def update()`_. For example, on Line 4, _`def update(delta_time)`_ uses the _`delta_time`_ parameter to sync and update the placement of all the sprites on the screen.

3. **Collision**: The process where your game checks whether an object runs into another object. Starting on Line 6, we check if Paul has run into the walls.

4. **`MY.player.location`**: On Line 6, this is the variable that represents the current location of Paul Python. 

5. **`MY.wall_height`**: Also on Line 6, this code command gives you the current height and width of the wall, so that Paul does not go through it.

6. **`handle-pillar_collision()`**: On Line 18, this function calls the _`init.py`_ file's function, which prevents Paul from going through pillars.

6. **`My.player.collides_with_boss()`**: On Line 21, this function checks if Paul runs into the Creeper.

7. **`player_pain_anim()`**: On Line 22, this function switches the art animation of Paul, to show that he's in pain when he collides with the boss.

8. **`MY.player_health -= 1`**: On Line 23, this variable is changed to remove one of Paul's health.
 
9. **`MY.player_hitbox.active = False`**: On Line 24, this is set to `False` when Paul collides with the boss, to give him time to recover and get away from the boss.

10. **Hitbox**: The invisible box in front of a character that shows the range they can attack. In our case, this is the range in front of Paul Python, where he can hit the Creeper with a melee attack. 

11. **`MY.player_hitbox.location`**: On Line 28, this identifies the space in front of Paul, when he attacks. Attacks only succeed if the target is in the hitbox.

12. **`pygame.math.Vector2()`**: On Line 28, this function lets us declare where the hitbox begins and ends for Paul. _`Vector2`_ is a method that comes from Pygame's _`math`_ library.

14. **`MY.player.location.x - 20`**: On Line 37, this is the first parameter in the parentheses. It tells us that we're looking to the left of Paul (because - 20 is negative on the X axis).

15. **`MY.player.location.y`**: On Line 37, this variable makes sure the hitbox starts on the right spot on the y axis.

15. **`MY.player_dir == RIGHT`**: Line 39 checks if Paul is facing to the right. If he is, then Lines 40-41 place the hitbox in front of Paul. 

16. **`MY.boss_health`**: This variable keeps track of how much health the Creeper has left.

# 3. Advice on Writing the Code

My instructions get a little trickier as we go through Level 6 in the book. Eventually, I ask you to write your own code. This section gives you some hints on how to write your code!

Player collides with walls: 

On Lines 6-7, we make sure that Paul doesn't collide with the wall on the left side of the screen. We use **_`MY.wall_height`_**, to include the width of the wall (so that Paul doesn't go through the wall).  

On Lines 9-10, you will need to remove the hashtags. This code will make sure that Paul doesn't walk through the wall on the right side of the screen.

On Line 11 in your **BossBattle.py** file, find the comment, **_`#TODO: Uncomment Lines 12-13 to make sure that Paul doesn't walk through the wall on the top of the screen`_**.  Make sure you remove the hash tags on Lines 12-13.

On Line 14, you'll find the comment, **_`#TODO: Copy the code here to make sure that Paul doesn't walk through the wall on the bottom of the screen`_**. You're going to write in the two missing lines of code, on Lines 15-16.

Lines 15-16 are a little similar to Lines 9-10. You use the **_`y`_** axis (like you did on Lines 12-13) instead of the **_`x`_** axis (which is what you used on Lines 9-10). Instead of _`WINDOW_WIDTH - My.wall_height`_, set the variable to **_`WINDOW_LENGTH - (MY.wall-height + 15)`_** because we're looking at the location of the **_`y`_** axis.

Here's the code that you need to type in, on Lines 15-16:

    **_`if MY.player.location.y > WINDOW_LENGTH - (MY.wall_height + 15):`_**
        **_`MY.player.location.y = WINDOW_LENGTH - (MY.wall_height + 15)`_**

Make sure you include the colon at the end of Line 15, and make sure you indent to the right at the beginning of Line 16.

Line 20 has the comment, _`#TODO: Copy the code here for Paul to lose health if he collides with the Creeper`_. You're going to write four lines of code under that one.

Starting on Line 21, this _`if`_ block checks if Paul collides with the boss. You'll start with the _`if`_ statement and then add in the function, _`MY.player.collides_with_boss()`_. Make sure you end the line with a colon.

On Line 22, make sure the code is indented, to the right of the **_`if`_** statement. Then type in **_`player_pain_anim()`_** on that line. It's the function that switches Paul's art to show his pain animation, when he collides with the Creeper. 

On Line 23 (with the same indentation), type **_`MY.player_health -= 1`_** to subtract one of Paul's health points when the two collide. 

On  Line 24 type _`MY.player_hitbox.active = False`_ to give Paul some time to recover before he is able to attack again. 

On Line 33, it shows the comment, _`#TODO: Copy the code here, to add the hit box to the left of Paul`_.  

On Line 34, type out _`elif MY.player_dir == LEFT:`_This will run if Paul faces to the left. 

On Line 35, make sure you are indented to the right, and then type _`MY.player_hitbox.location = pygame.math.Vector2`_( on that line. Just like Line 31, you're breaking up the code statement into two lines. 

On Line 36, make sure you're indented to the right of Line 35, and then type the rest of the code statement _`MY.player.location.x - 20, MY.player.location.y`_) on the new line. 

On Line 37 it contains the comment, _`#TODO: Write the code here, to add the hit box to the right of Paul`_.  

On Lines 38-40, you're going to write the code that sets the hitbox to the right of Paul, when he faces to the right: 

On Line 42, find the comment, _`#TODO: Copy the code here, to reduce Creeper's health when he gets attacked`_. Under that, you're going to write three lines of code. This first line of code checks if Paul's hitbox is active and if the Creeper is in the hitbox. 

On Line 44, this line of code will reduce the Creeper's health by one point, when Paul hits him.  

On Line 45 this is the last line under the if statement. Type the code that makes Paul's hitbox inactive

On Line 47, the _`player_attack_update()`_ function makes the hitbox active and starts Paul's attack animation. 

On Line 49, the _`update_assets(delta_time)`_function updates the assets to make sure all the animations are running.  

On Line 51, the _`check_win()`_ function checks if you've defeated the Creeper or lost all your health. 

On Line 53, the _`check_events()`_ function checks to see if you closed the game or if you pressed Click here to play again, to restart the game. 

On Lines 56-58, the three statements manage the game states (the different parts of the game): playing the game (Line 56), animating the "Game Over" or "You Win" overlay (Line 57), and the Play Again screen (Line 58). Line 61 runs the game. 

# 4. The Final Code

I included a solution file for Level 6: Boss Battle. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Boss Battle Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level6/BossBattle.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-1):** In this challenge, you are going to...

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-2):** In this second challenge, you are going to...


## More Level 6 Resources

In addition to this Online Articles page and the instructions for our Level 6 challenges, we also have a Help Page, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 6: Help](https://github.com/CodaKids/Python1/wiki/Level-6:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 6: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-6:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 6: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-6:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 6: Rewards](https://github.com/CodaKids/Python1/wiki/Level-6:-Rewards)** - If you completed the Boss Battle program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT** Award digital download, to show off your accomplishment!

## Level 7

After you're completely done with Level 6 (did you do the challenges?), then it's time to move on to Level 7! While you read through Level 7 in your book, you can check out the resources from **CHARACTER**, as he teaches you how to build the IncrediCards program:

* [Level 7: IncrediCards - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-7:-IncrediCards:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase!

--Queen Cobra

