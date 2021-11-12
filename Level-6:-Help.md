Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

You'll want to make sure that your Level 6 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#1-play-the-game)** - To see how the final version of the boss battle program looks like (after you go through the instructions), run the [Boss Battle](https://github.com/CodaKids/Python1/blob/master/Level6/BossBattle.py) program.

1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!

1. **[Hints on Writing Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#3-hints-on-writing-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!

1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this game it's up to you two to help build this Boss Battle simulator. Paul is off fighting some Virobots, and he's going to need the simulator done in order to understand how he can defeat the Cryptic Creeper. And I'm not sure where SideWinder has slithered off to.

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 6 program - Boss Battle:

* [Boss Battle for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21118&authkey=AE3dq4Op2DCBxWs)
* [Boss Battle for Mac](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21116&authkey=AHzWO8xlVkFwqgA)

# 2. Glossary of Terms

Let's start with some definitions so that you know what all the words mean, that I've been telling you during class:

1. **from init import**: This code imports the **init.py** file, which sets up the game and includes game features and functions that you'll use throughout this game.

2. **def update**: The format of this line of code will usually have a parentheses after it looking like _`def update()`_. This function updates whatever is inside of the parentheses. For example, on Line 5, you will find _`def update(delta_time)`_, which updates the delta time.

3. **Collision**: The process where your game checks whether an object has collided with another object. In this case, we check if Paul Python has collided with the walls. 

4. **MY.wall_height**: This code command gives you the current height of the wall, but it also accounts for the width of the wall so that Paul does not go through the wall.

5. **MY.player.location**: This is the code command that represents the current location of Paul Python in the window space of the program, but also relative to other objects. 

6. **handle-pillar_collision()**: This function calls the _`init.py`_ function that prevents Paul from going through pillars.

7. **player_pain_anim()**: This is a command that switches the art animation of Paul. He goes from the original art animation that Paul starts with to his pain animation when he collides with the boss. 

8. **MY.player_health -= 1**: This code commands happens after Paul collides with the boss and the result is subtracting one from Paul's health. 
 
9. **MY.player_hitbox.active = False**: This is a code command that also happens after Paul collides with the boss, and this gives Paul time to recover and get away from the boss.

10. **Hitbox**: The invisible box-like area in front of a character that shows the range they can attack. In our case, this is the range in front of Paul Python, where he can hit the Creeper with a melee attack. 

11. **pygame.math.Vector2()**: This method lets us declare where the hitbox begins and ends specifically for Paul, but this can also apply to the boss and the collision area of his hitbox with Paul's hitbox area. 

12. **MY.player_hitbox.location**: This identifies the space in front of Paul, when he attacks. Attacks only succeed if the target is in the hitbox. 

13. **pygame.math.Vector2()**: This method comes from Pygame's math library. Vector2 is a method that determines where the hitbox space is. Vector2 means it's a two-dimensional vector, because this is a 2-dimensional or flat game. 

14. **MY.player.location.x-20**: This is the first parameter in the parentheses. It tells us that we're looking to the left of Paul (because - 20 makes it negative on the X axis).

15. **MY.player.location.y**: This is another parameter that focuses on the y-axis movement of the character. However, there is no need in this program to look up and down so we will not be using this function. 

16. **MY.boss_health**: This is the variable that keeps track of the health of the boss that the character is fighting as opposed to _`MY.player_health`_.

# 3. Hints on Writing Code

My instructions get a little trickier as we go through Level 6 in the book. Eventually, I ask you to write your own code. This section gives you some hints on how to write your code!

* Player collides with walls: 

* Lines 7-8 are explained: 

* Machine generated alternative text:

This stops you from leaving the left side of the screen. 

Lines 9-10 are uncommented: 

Machine generated alternative text:

This stops you from leaving the right side of the screen. 

Lines 11-12 are copied: 


This stops you from leaving the top of the screen. 

Lines 13-14 are directed: 


This stops you from leaving the bottom of the screen. 

Copy the Timer on line 16 

Setting up player/Paul's hit box (that he takes with him): 

Lines 18-19 are explained 


Puts the hitbox above Paul when facing up 

Lines 20-21 are uncommented 


Puts the hitbox below Paul when facing down 

Lines 22-23 are copied 


Puts the hitbox to Paul's left when facing left 

Note it is x - 20 (negative) 

Lines 24-25 are directed 


Puts the hitbox to Paul's right when facing right 

To the right is same but positive (+ 20) 

Lines 32-43 are Paul attacking - Isabella to figure out what each line does (and if we need it) 

Lines 45-47 reduce boss' health when you attack him. 


Note: Might update this code. Might need to remove some instances of "My.player_hitbox" 

Lines 52-62 are Creeper attacking - Isabella to figure out what each line does (and if we need it) 

Lines 62-74 - Calling the functions and states in the Init.py file. We can probably just mention this in passing. 

# 4. Final Code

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

