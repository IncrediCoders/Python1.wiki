<img src="https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Wiki%20Assets/Level_6/level6_chall-1_avatar.png" width="200"/>

_**Queen Cobra** added this page on June 6, 2025_

<br/>

Let's begin your first challenge for Level 6!

You're going to add in sound files to the game, so that you can hear when Paul and the Cryptic Creeper attack!

To find the Level 6 Challenge 1 code template, open the **Level 6** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [BossBattle_Challenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level6/Challenges/Challenge1/BossBattle_Challenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-1#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-1#write-your-own-code)

# Explaining the Code

On Line 2, _`from init import *`_ initializes the program by running the **init.py** file. This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 4, _`def update(delta_time)`_ updates each time a key is pressed or a mouse button is clicked (these are called _events_). Although the game is only played with the keyboard, we also check for mouse clicks to start the game, to play the game again (after it ends), and to close the window. This function will continuously check for these events while the game is running.

The comment on Line 5 says, _`# Check if Paul collides with the walls`_. Lines 6-13 check whether or not the Paul Python sprite collides with the four walls. They make sure the Paul sprite doesn't appear inside of the walls.

On Line 6, _`if MY.player.location.x < MY.wall_height:`_ checks to see if the current location of the player sprite is less than the maximum height from the dimensions of the wall. This code makes sure that the character is rendered to the right side of the left wall.

On Line 7, _`MY.player.location.x = MY.wall_height`_ is run if the _`if`_ statement on Line 6 is true, and it sets the player's location to the maximum height set by the dimensions of the wall.

On Line 8, _`if MY.player.location.x > WINDOW_WIDTH - MY.wall_height:`_ checks to see if the current location of the player sprite is greater than the width of the window, subtracted by the maximum height from the dimensions of the wall. This code makes sure that the character is rendered to the left side of the right wall.

On Line 9, _`MY.player.location.x = WINDOW_WIDTH - MY.wall_height`_ is run if the _`if`_ statement on Line 8 is true, and it sets the player's location to the location that is the width of the window, subtracted by the height of the wall.

On Line 10, _`if MY.player.location.y < MY.wall_height:`_ checks to see if the current location of the player sprite is less than the maximum height from the dimensions of the wall. This code makes sure that the character is rendered below the top wall.

On Line 11, _`MY.player.location.y = MY.wall_height`_ is run if the _`if`_ statement on Line 10 is true, and it sets the player's location to the maximum height set by the dimensions of the wall.

On Line 12, _` if MY.player.location.y > WINDOW_LENGTH - (MY.wall_height + 15):`_ checks to see if the current location of the player sprite is greater than the length of the window, subtracted by the height of the wall plus 15. This code makes sure that the character is rendered above the bottom wall.

On Line 13, _`MY.player.location.y = WINDOW_LENGTH - (MY.wall_height + 15)`_ is run if the _`if`_ statement on Line 12 is true, and it sets the player's location to the length of the window, subtracted by the height of the wall plus 15.

On Line 15, the _`handle_pillar_collision()`_ function runs when Paul collides with a pillar. There's code in this function that checks to see the location of Paul's sprite.

> ### Collision
>   
> A collision is the intersection of two objects attempting to occupy the same space. We use collision functions as a way to resolve two objects that cannot exist in the same space.

The comment on Line 17, _`# Paul loses health if he collides with the Creeper`_, explains that Lines 18-21 decrement Paul's health if he runs into the Creeper. In other words, it removes one of Paul's health points.

On Line 18, _`if MY.player.collides_with_boss():`_ checks to see if Paul has collided with the Creeper, which is the boss. In this code block (Lines 18-21), if Paul does collide with the Creeper, then Paul's pain animation plays, he loses one health, and his hitbox isn't active for a short time (to give the player a chance to run away).

> ### Hitbox
>   
> A hitbox is a border in which some object exists regardless of what is displayed. We use hitboxes to determine collisions and attacks in Level 6 for pillar collision, boss collision and boss/player attack damage. 


On Line 19, the _`player_pain_anim()`_ function runs, if the statement is true on Line 18 (if Paul runs into the Creeper). This function displays Paul's pain animation.

On Line 20, _`MY.player_health -= 1`_ subtracts one health from the player's current health, so the player's health goes down one hit point from its current value. For example, if Paul had 5 hit points and ran into the Creeper, then he would lose one hit point and would now have 4 hit points.

On Line 21, _`MY.player_hitbox.active = False`_ allows the player time to recover and move away from the boss by removing the active hitbox for a few seconds. 

Next, you should see the comment on Line 23, _`#TODO: Write code here to play a sound when Paul gets hit`_.

**NEW CODE**: On Lines 24-27, you're going to write your own code that plays a sound when Paul gets hit by the Creeper or the Creeper's projectiles. See the next section, "Write Your Own Code", for guidance.

The comment on Line 29, _`# Add Paul's hitbox depending on his direction`_, explains what Lines 30-41 do.

On Line 30, _`if MY.player_dir == UP:`_ checks to see if the direction that the player is facing up. This code block (Lines 30-32) places Paul's hit box above him, when he's facing up.

On Lines 31-32,  _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y - 20)`_ sets the hit box above Paul, since he's facing up (Line 30). We put this code on two lines because it's a long code statement! We want to make sure each line of code is short enough, so that we can refer to it in the book. 

On Line 33, _`elif MY.player_dir == DOWN:`_ checks to see if the direction that the Paul sprite is facing is down.

On Lines 34-35, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 10, MY.player.location.y + 25)`_ runs if the _`if`_ statement on Line 33 is true (if Paul is facing down). It sets the hitbox below the character.

On Line 36, _`elif MY.player_dir == LEFT:`_ checks to see if the direction that the Paul sprite is facing is to the left.

On Lines 37-38, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 20, MY.player.location.y)`_ checks if Line 36 is true (if Paul is facing left). It so, it sets the hitbox to the left of the Paul sprite.

On Line 39, _`elif MY.player_dir == RIGHT:`_ checks to see if the direction that the Paul sprite is facing is to the right.

On Lines 40-41, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y)`_ runs if Line 39 is true (if Paul is facing right). It sets the hitbox to the right of the Paul Python sprite.

The comment on Line 43, _`# Reduce Creeper's health when he gets attacked`_, explains what happens on Lines 44-50.

On Line 44, _`if MY.player_hitbox.active and MY.boss.collides_with_hitbox():`_ checks to see if the player attacks the Creeper (the boss). 

**NEW CODE**: On Lines 46-48, you're going to write your own code that plays a sound when Paul attacks the Creeper. See the next section, "Write Your Own Code", for guidance.

On Line 49, _`MY.boss_health -= 1`_ runs, after the sound is played that you wrote the code for. The Creeper's health is reduced by one hit point.

On Line 50, _`MY.player_hitbox.active = False`_ gives the boss time to recover. This prevents the player from hitting the Creeper repeatedly and rapidly, to do a lot of damage at once. That would make the game too easy!

On Line 52, _`player_attack_update()`_ makes sure we run all of the attack animations for both the player and the Creeper. 

On Line 54, _`update_assets(delta_time)`_ updates all the animations and other information about the level, according to the _`delta_time`_ variable. This keeps all the animations on the level in sync.

On Line 56, the _`check_win()`_ function runs. It checks to see if the player has won (if the Creeper ran out of health points) and updates the game state to display the Win or Lose animated overlay. The _Win_ or _Lose_ text animates over the screen.

Line 58 shows the comment, _`#TODO: Write code here to play a sound when Paul wins or loses`_.

**NEW CODE**: On Lines 59-64, you're going to write your own code that plays a sound when Paul wins or loses. See the next section, "Write Your Own Code", for guidance.

On Line 66, _`check_events()`_ goes through each of the separate coding events, and it runs each event when it comes up in the game.

The comment on Line 68, _`# Register the game states`_, explains Lines 69-72.

Lines 69-72 register the game states. 
* On Line 69, _`Manager.register(sys.modules[__name__])`_ registers the current file. 
* On Line 70, _`Manager.register(GameOver)`_ registers the Game Over screen (at the end of the game). 
* On Line 71, _`Manager.register(PlayAgain)`_, registers the Play Again option. 
* On Line 72, _`Manager.register(Intro)`_, registers the Intro screen. This is the screen that starts the game. It shows the game title and graphic, it tells you how to play the game, and it provides the player a chance to rest and play the game when they're ready.

> ### Game States
>   
> A Game State is an initialization of attributes for how the game is set up in a point in time. In Level 6, we intialize four different states: Gameplay, GameOver, PlayAgain, and Intro. These states allow our game to progress to other states and allow users to jump back and forth between playing the game, ending the game, replaying the game, and the introduction. To learn more about game states, see [Level 4: States](https://github.com/IncrediCoders/Python1/wiki/Level-4:-States).


The comment on Line 74, _`# Run the game`_, explains Line 75.

On Line 75, _`Manager.run(SCREEN, WINDOW, BLACK, "CHALLENGE1")`_ runs the game and opens a new window for the game.

# Write Your Own Code

Head back to Line 23, where you'll see the code comment, #_`TODO: Write code here to play a sound when Paul gets hit`_.

On Lines 24-27, you're going to write the code that plays a sound when Paul gets hit:

* On Line 24: 
    * _**Type in**_ _`if`_ to start a statement that checks if Paul has collided with one of Creeper's projectiles.
    * _**Add a space**_, and then _**type in**_ the _`MY.player.collides_with_projectile()`_ function.
    * _**Add a colon**_ at the end of the statement.

* On Line 25, you're going to load Paul's sound file. If the statement from Line 24 is true, then when Paul gets hit by one of Creeper's projectiles, the _`mixer`_ function loads the sound file. Follow these instructions: 
    * Make sure you indent this line to the right of Line 24. 
    * _**Type in**_ the _`mixer.music.load()`_ function.
    * In the parentheses, type in the _`get_file("Assets/PaulHit.wav")`_ function as the parameter. This points to the **"PaulHit.wav"** file. 
    * Be sure to include both sets of parentheses.

* On Line 26, you use the mixer module to play the sound that you just loaded, for Paul getting hit. (In the **init.py** file, we imported the _`mixer`_ module from _`pygame`_.) Follow these instructions:
    * Make sure you're at the same indentation level as Line 25.
    * **Type** _`mixer`_, a period, _`music`_, another period, _`play`_, and end with the double parentheses (since it's a function). You don't have a parameter to include in the parentheses (so they are empty). 
    * The final code is _`mixer.music.play()`_ on Line 26.

* On Line 27, the last step is to set the _`MY.player_hitbox.active`_ variable to _`False`_. This will turn off Paul's hit box temporarily, so that he doesn't rapidly lose a lot of health. Follow these instructions:
    * You should be at the same indentation level as on Lines 25-26. 
    * Type in the MY.player_hitbox.active variable. This variable determines whether the hitbox is active, which means it set whether or not a projectile (or the Creeper) can hurt Paul during this time.
    * _**Add a space**_, _**an equal sign**_, and _**another space**_.
    * _**Type in**_ the _`False`_ Boolean. 

Next, you should see the code comment on Line 45, _`#TODO: Write code here to play a sound when Creeper is attacked`_.

On Lines 46-48, you are going to write the code that plays a sound when the Creeper is attacked:

* On Line 46, you are already inside an _`if`_ block. The initial _`if`_ statement (on Line 44) checks if the Creeper was attacked. On this line (Line 46), you'll load another sound file using the mixer module. Follow these instructions:
    * _**Indent four spaces to the right**_ (from the _`if`_ statement on Line 44; this should be at the same indentation level as the comment on Line 45).
    * _**Type in**_ the _`mixer.music.load()`_ function, like you did on Line 25.
    * Inside the parentheses, _`type in`_ the _`get_file("Assets/BossHit.wav")`_ function as the parameter.
    * Be sure to include quotation marks around the file name, inside the parentheses, as well as both sets of parentheses.

* On Line 47, you'll set the volume. In this case, _`0.4`_ works well. We use the mixer module once again to set the volume of this sound file:
    * At the same indentation level, _**type in**_ the _`mixer.music.set_volume()`_ function.
    * Inside the parentheses, enter _`0.4`_ as the parameter, to set the volume of our **BossHit.wav** file.

* On Line 48, you're going use the mixer module to play the loaded sound file: 
    * You should be at the same indentation level as Lines 45-47.
    * _**Enter the same code**_ that you used on Line 26.

We're ready to fill in our final section! Find the code comment on Line 58, _`#TODO: Write code here to play a sound when Paul wins or loses`_.

On Lines 59-64, you're going to write the code to play a sound when Paul wins and a different sound when Paul loses:

* On Line 59, we start by checking to see if the boss health is less than or equal to zero:
    * _**Type**_ _`if`_ on the line.
    * In this case, we're going to include the conditional statement in parentheses. This is another way to write an _`if`_ statement. _**Type in the two parentheses**_ right after the _`if`_ keyword.
    * Inside the parentheses, _**type in**_ the _`MY.boss_health`_ variable.
    * After the variable, _**add a space**_, then _**type in**_ the "less than or equal to" operator, which looks like _`<=`_ in the code.
    * _**Type in another space**_, and _**type in**_ _`0`_ while you're still inside the parentheses. As mentioned, this will check if Creeper's health is less than or equal to zero, which means the Creeper lost the battle.
    * _**Add a colon**_ at the end of Line 59, because you're starting your _`if`_ block (Lines 59-61).
    * The final code on Line 59 is _`if(MY.boss_health <= 0):`_

* On Line 60, if the above statement on Line 59 is true (Creeper lost all his life), then you will now load the sound file that plays the winning music for Paul:
    * _**Indent four spaces**_ to the right of Line 59.
    * _**Copy in the same line of code**_ as what you wrote on Line 46.
    * _**Replace the previous sound file**_ with the _`Assets/Win.wav`_ file name.
    * Be sure to include the file name in quotation marks, inside the parentheses. Also, be sure to include both sets of parentheses.

* On Line 61, using the same mixer module, you'll play the sound for the file you loaded on Line 60:
    * Make sure you're indented at the same level as Line 60.
    * _**Enter the same line of code**_ that you wrote on Line 48.

* On Line 62, you'll write the code to determine what happens if Paul loses (if he runs out of health). You'll use an _`elif`_ statement to check if the player's health is less than or equal to zero:
    * This line of code is similar to Line 59.
    * _**Type in**_ _`elif`_ to start the line.
    * _**Add parentheses**_. 
    * Inside the _`elif()`_ parentheses, _**type in**_ the _`MY.player_health`_ variable.
    * After the variable, _**add a space**_, and then _**type in**_ the "less than or equal to" operator: _`<=`_
    * _**Add another space**_, then _**type in**_ _`0`_ as the value you check.
    * After the parentheses, _**add a colon**_.

* On Line 63, if the statement on Line 62 is true (if Paul ran out of health), then the _`mixer.music`_ library loads the sound file for when Paul loses:
    * Make sure you're indented at the same level as Lines 60-61. You should be indented to the right of Line 62.
    * _**Type in**_ the _`mixer.music.load()`_ function.
    * Inside the parentheses, _**type in**_ _`get_file("Assets/Lose.wav")`_ (including the quotation marks and parentheses). This will load the **Lose.wav** file to play the music for Paul losing. 

* On Line 64, at the same indentation level as Line 63, _**type in**_ _`mixer.music.play()`_ function. This is the same line of code as Line 61. You don't need to add anything into the parentheses. This will play the **Lose.wav** file.

That's it! Run the code and see if it works!

# The Final Code

I included a solution file for Level 6: Boss Battle Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Boss Battle Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level6/BossBattle_Challenge1_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the other challenge to battle the Creeper and learn more! When you're done, you can move on to Level 7, IncrediCards!

## Take the other Challenge!

**[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-2):** In this challenge, you are going to add in another plasma ball projectile for the Cryptic Creeper to attack with.

## More Level 6 Resources

In addition to this Online Articles page and the instructions for our Level 6 challenges, we also have a Help Page, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 6: Help](https://github.com/CodaKids/Python1/wiki/Level-6:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 6: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-6:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 6: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-6:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 6: Rewards](https://github.com/CodaKids/Python1/wiki/Level-6:-Rewards)** - If you completed the Boss Battle program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **Mech Award** digital download, to show off your accomplishment!

## Level 7

After you're completely done with Level 6 (did you do the challenges?), then it's time to move on to Level 7! While you read through Level 7 in your book, you can check out the resources from Grafika & Syntax, as they teach you how to build the IncrediCards program:

* [Level 7: IncrediCards - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-7:-IncrediCards:-All-Online-Resources)

I hope you had fun learning about the Boss Battle!

--Queen Cobra