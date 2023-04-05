Let's begin your first challenge for Level 6!

You're going to add in sound files to the game, so that you can hear when Paul and the Cryptic Creeper attack!

To find the Level 6 Challenge 1 code template, open the **Level 6** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [BossBattle_Challenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level6/Challenges/Challenge1/BossBattle_Challenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-1#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-1#write-your-own-code)

# Explaining the Code

On Line 2, _`from init import *`_ initializes the program by running the **init** file. This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 4, _`def update(delta_time)`_ updates each time a key is pressed or a button is clicked (these are called an events). This method will continuously check for these events while the game is running.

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

On Line 18, _`if MY.player.collides_with_boss():`_ checks to see if Paul has collided with the Creeper, which is the boss. In this code block (Lines 18-21), if Paul does collide with the Creeper, then Paul's pain animation plays, he loses one health, and his hitbox isn't active for a short time (to give the player a chance to run away).

On Line 19, the _`player_pain_anim()`_ function runs, if the above statement is true on Line 18. This function displays Paul's pain animation.

On Line 20, _`MY.player_health -= 1`_ subtracts one health from the player's current health, so the player's health goes down one hit point from its current value.

On Line 21, _`MY.player_hitbox.active = False`_ allows the player time to recover and move away from the boss by removing the active hitbox for a few seconds. 

**NEW CODE**: On Lines 24-27, you're going to write your own code that plays a sound when Paul gets hit by the Creeper or the Creeper's projectiles. See the next section, "Write Your Own Code", for guidance.

On Line 30, _`if MY.player_dir == UP:`_ checks to see if the direction that the player is facing up. This code block (Lines 30-32) places Paul's hit box above him, when he's facing up.

On Lines 31-32,  _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y - 20)`_ runs. We put this on two lines code because it's a long code statement! We want to make sure each line of code is short enough, so that we can refer to it in the book. If this statement is true, then it will set the hitbox for when the player goes up.

On Line 33, _`elif MY.player_dir == DOWN:`_ checks to see if the direction that the player is going is down.

On Lines 34-35, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 10, MY.player.location.y + 25)`_ runs if the _`if`_ statement on Line 33 is true. It sets the hitbox below the character for when the player goes down.

On Line 36, _`elif MY.player_dir == LEFT:`_ checks to see if the direction that the player is going is to the left.

On Lines 37-38, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 20, MY.player.location.y)`_ checks if Line 36 is true. It so, it sets the hitbox to the left of the player, for when the player goes to the left.

On Line 39, _`elif MY.player_dir == RIGHT:`_ checks to see if the direction that the player is going is to the right.

On Lines 40-41, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y)`_ runs if the Line 39 is true. It sets the hitbox for when the player goes to the left.

On Line 44, _`if MY.player_hitbox.active and MY.boss.collides_with_hitbox():`_ checks to see if the player attacks the Creeper (the boss). 

**NEW CODE**: On Lines 46-48, you're going to write your own code that plays a sound when Paul attacks the Creeper. See the next section, "Write Your Own Code", for guidance.

On Line 49, _`MY.boss_health -= 1`_ runs, after the sound is played that you wrote the code for. The Creeper's health is reduced by one hit point.

On Line 50, _`MY.player_hitbox.active = False`_ gives the boss time to recover. This prevents the player from hitting the Creeper a lot repeatedly, to do a lot of damage at once. 

On Line 52, _`player_attack_update()`_ makes sure we run all of the attack animations for both the player and the Creeper. 

On Line 54, _`update_assets(delta_time)`_ updates all the animations and other information about the level, according to _`delta_time`_. This keeps all the animations on the level in sync.

On Line 56, the _`check_win()`_ function runs. It checks to see if the player has won. If so, it runs the ending code that starts on Line 66.

**NEW CODE**: On Lines 59-64, you're going to write your own code that plays a sound when Paul wins or loses. See the next section, "Write Your Own Code", for guidance.

On Line 66, _`check_events()`_, this line will go through each of the separate coding events, and it runs each event when it come up in the game.

Lines 69-72 register the game states. Line 69, _`Manager.register(sys.modules[__name__])`_ the current file. Line 70, _`Manager.register(GameOver)`_, registers the game over screen (at the end of the game). Line 71, _`Manager.register(PlayAgain)`_, registers the play again option. Line 72, `_Manager.register(Intro)_`, registers the intro screen. 

On Line 74, _`Manager.run(SCREEN, WINDOW, BLACK, "CHALLENGE1")`_, runs the game and opens a new window for the game.

# Write Your Own Code

On Lines 23-27, you're going to write the code to play a sound when Paul gets hit:

* On Line 24, start with an `_if_` statement that checks to see if Paul has collided with an object (or projectile).
    * Use the `_MY.player.collides_with_projectile()_` function.
    * Be sure to include a colon at the end of the statement.

* On Line 25, make sure you indent this line to the right of Line 24. If the statement from Line 24 is true, then when Paul gets hit by one of Creeper's projectiles, the mixer loads the **"Assets/PaulHit.wav"** music file.

* On Line 26, also using the mixer music, you want to play the sound that you just loaded for Paul getting hit. 

* On Line 27, there is one more step which is to return true because this information that Paul got hit will be used elsewhere in this level.

On Lines 45-48, you are going to be writing the code to play a sound when the Creeper is attacked:

On Line 46, since you already have the initial if statment to check if the Creeper was attacked, you can start with loading the sound file using mixer music for the sound.

On Line 47, it is important to consider setting the volume, in this case 0.4 works, and use the mixer music once again to set it to this level.

On Line 48, you are going use the mixer music to actually play the loaded sound file.

On Lines 59-64 is where you are going to be writing the code to play a sound when Paul wins or loses:

On Line 59, start with checking to see if the boss health is less than equal to zero.

On Line 60, (make sure that this line is indented) if the above statment is true, you should load (from mixer music) the file that plays the winning music for Paul.

On Line 61, using the same mixer music, you need to play that sound once it is loaded.

On Line 62, you now move on to if Paul loses so use another coding statment to see if the bosses' health is greater than zero.

On Line 63, if the statment on Line 62 is true, then you should load (from the mixer music) the sound file for Paul's losing music.

On Line 64, using the same mixer music, you need to play that sound once it is loaded.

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