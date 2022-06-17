Let's begin your second challenge for Level 6!

In this challenge, you are going to add in another plasma ball projectile for the Cryptic Creeper to attack with!

To find the Level 6 Challenge 2 code template, open the **Level 6** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [BossBattle_Challenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level6/Challenges/Challenge2/BossBattle_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-2#write-your-own-code)

# Explaining the Code

On Line 2, _`from init import *`_, initializes the program (init). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 4, _`def update(delta_time)`_ updates each time a key is pressed or a button is clicked (these are called an events). This method will continuously check for these events while the game is running.

On Line 6, _`if MY.player.location.x < MY.wall_height:`_ checks to see if the current location of the player sprite is less than the maximum height from the dimensions of the wall.

On Line 7, _`MY.player.location.x = MY.wall_height`_ is run if the if statment on Line 6 is true, and it sets the player's location to the maximum height set by the dimensions of the wall.

On Line 8, _`if MY.player.location.x > WINDOW_WIDTH - MY.wall_height:`_ checks to see if the current location of the player sprite is greater than the width of the window subtracted by the maximum height from the dimensions of the wall.

On Line 9, _`MY.player.location.x = WINDOW_WIDTH - MY.wall_height`_ is run if the if statment on Line 8 is true, and it sets the player's location to the location that is the width of the window subtracted by the height of the wall.

On Line 10, _`if MY.player.location.y < MY.wall_height:`_ checks to see if the current location of the player sprite is less than the maximum height from the dimensions of the wall.

On Line 11, _`MY.player.location.y = MY.wall_height`_ is run if the if statment on Line 10 is true, and it sets the player's location to the maximum height set by the dimensions of the wall.

On Line 12, _` if MY.player.location.y > WINDOW_LENGTH - (MY.wall_height + 15):`_ checks to see if the current location of the player sprite is greater than the length of the window subtracted by the height of the wall plus 15.

On Line 13, _`MY.player.location.y = WINDOW_LENGTH - (MY.wall_height + 15)`_ is run if the if statment on Line 12 is true, and it sets the player's location to the the length of the window subtracted by the height of the wall plus 15.

On Line 15, _`handle_pillar_collision`_ this function is run when Paul run into a pillar and there is code in this function that checks to see the location of Paul's sprite.

On Line 18, _`if MY.player.collides_with_boss():`_ checks to see if Paul has collided with the Creeper which is the boss.

On Line 19, _`player_pain_anim()`_ if the above statment is true on Line 18, you run this function which displays the player's pain animation.

On Line 20, _`MY.player_health -= 1`_ subtracts one health from the player's current health, so if the player had been hit before, it would go down one more from that value.

On Line 21, _`MY.player_hitbox.active = False`_ allows the player time to recover and move away from the boss by removing the active hitbox for a few seconds. 

On Line 24, _`if MY.player_dir == UP:`_ this is checking to see if the direction that the player is going is up.

On Lines 25-26,  _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y - 20)`_ if the above statment is true, then it will set the hitbox for when the player goes up.

On Line 27, _`elif MY.player_dir == DOWN:`_ this is checking to see if the direction that the player is going is down.

On Lines 28-29, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 10, MY.player.location.y + 25)`_ if the above statment is true, then it will set the hitbox for when the player goes down.

On Line 30, _`elif MY.player_dir == LEFT:`_ this is checking to see if the direction that the player is going is to the left.

On Lines 31-32, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 20, MY.player.location.y)`_ if the above statment is true, then it will set the hitbox for when the player goes to the left.

On Line 33, _`elif MY.player_dir == RIGHT:`_ this is checking to see if the direction that the player is going is to the right.

On Lines 34-35, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y)`_ if the above statment is true, then it will set the hitbox for when the player goes to the left.

On Line 38, _`if MY.player_hitbox.active and MY.boss.collides_with_hitbox():`_ this is the setup to the code that you write which is checking to see if the Creeper has been attacked. 

On Line 39, _`MY.boss_health -= 1`_, after the boss is attacked and hit, the health of the boss will go down by 1.

On Line 40, _`MY.player_hitbox.active = False`_, gives the boss time to recover/retreat to avoid spamming hitting them and doing a lot of damage at once.

On Line 57, _`if projectile.collides_with(MY.player):`_, checks to see if Paul was hit by a projectile, and if he is, the following indented coded is run.

On Line 58, _`MY.player_health -= MY.proj_damage`_, this is subtracting health from my player (Paul) as a result of being hit by a projectile.

On Line 59, _`player_pain_anim()`_, this is a function that runs the animation for when the player (Paul) is hit by a projectile.

On Line 60, _`MY.player.hit = True`_, this is a timed function that gives the player immunity once hit by the projectile so that they have some time to escape or move away from whatever they hit.

On Line 62, _`player_attack_update() `_ updates all of the attack animations for both the player and the Creeper. 

On Line 64, _`update_assets(delta_time) `_ updates all the animations and other information about the level according to delta_time which keeps all the animations on the level in sync.      

On Line 66, _`check_win()`_, this runs and it is a check to see if the player has won, if they have one, it runs the ending code starting on Line 66.

On Line 68, _`check_events()`_, this line will go through each of the seperate coding events, and run them as they apply in the game

On Line 71, _`Manager.register(sys.modules[__name__]) # The current file`_, Line 72, _`Manager.register(GameOver)`_, Line 73, _`Manager.register(PlayAgain)`_, and Line 74, _`Manager.register(Intro)`_, similar to other levels, these are registering the game states. 

On Line 77, _`Manager.run(SCREEN, WINDOW, BLACK, "CHALLENGE1")`_ runs the game and opens a new window for the game.

# Write Your Own Code

On Line 43, you start with writing the code for a "for" loop that accounts for the projectiles in a square around the creeper. The pseudo-code for this would be: for a projectile in the player's shield projectile list...try and make that into an actual coded statement.

On Line 45, you are going to start a nested "if" loop that checks if the projectile has moved to the right, remember that the dimensions for "x" has to be in between 320 and 480, and they "y" has to be 240.

On Line 46, (remember to indent) if the above statement is true, then add the projectile velocity to the location of the projectile on the x-axis.

On Line 48, you are going to start a nested "elif" loop that checks if the projectile has moved down, remember that the dimensions for "x" has to be 480 and the range for "y" has to be in between 240 and 400.

On Line 49, (remember to indent) if the above statement is true, then add the projectile velocity to the location of the projectile on the y-axis.

On Line 51, you are going to start a nested "if" loop that checks if the projectile has moved to the left, remember that the dimensions for "x" has to be in between 320 and 480, and they "y" has to be 400.

On Line 52, (remember to indent) if the above statement is true, then subtract the projectile velocity by the location of the projectile on the x-axis.

On Line 54, you are going to start a nested "if" loop that checks if the projectile has moved up remember that the dimensions for "x" has to be in between 240 and 320, and they "y" has to be less than or equal to 400.

On Line 55, (remember to indent) if the above statement is true, then subtract the projectile velocity by the location of the projectile on the y-axis.


# The Final Code

I included a solution file for Level 6: Boss Battle Challenge 2. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Boss Battle Challenge 2 - Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level6/BossBattle_Challenge2_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

When you're done, you can move on to Level 7, IncrediCards!

## More Level 6 Resources

In addition to this Online Articles page and the instructions for our Level 6 challenges, we also have a Help Page, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 6: Help](https://github.com/CodaKids/Python1/wiki/Level-6:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 6: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-6:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 6: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-6:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 6: Rewards](https://github.com/CodaKids/Python1/wiki/Level-6:-Rewards)** - If you completed the Boss Battle program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **Mech Award** digital download, to show off your accomplishment!

## Level 7

After you're completely done with Level 6 (did you do both challenges and get your reward?), then it's time to move on to Level 7! While you read through Level 7 in your book, you can check out the resources from Grafika & Syntax, as they teach you how to build the IncrediCards program:

* [Level 7: IncrediCards - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-7:-IncrediCards:-All-Online-Resources)

Thank you for helping build the Boss Battle simulation, so that Paul Python could have a fighting chance!

--Queen Cobra