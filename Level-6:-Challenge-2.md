<img src="https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Wiki%20Assets/Level_6/level6_chall-2_avatar.png" width="200"/>

_**Queen Cobra** added this page on June 6, 2025_

<br/>

Let's begin your second challenge for Level 6!

In this challenge, you are going to add in another plasma ball projectile for the Cryptic Creeper to attack with!

To find the Level 6 Challenge 2 code template, open the **Level 6** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [BossBattle_Challenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level6/Challenges/Challenge2/BossBattle_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-6:-Challenge-2#write-your-own-code)

# Explaining the Code

Line 1 includes the code comment, _`# Runs the init.py file and imports the libraries`_. This explains what Line 2 does.

On Line 2, _`from init import *`_ initializes the program. This runs code from the **init.py** file that sets up the file path for the images and text file, it gets the fonts ready for this game, it sets the window size, it loads the images, and it includes the code that handles collision in the game (when one object touches another). This Line 2 statement allows you to use all the information in that file, for the rest of your program.

> ### Collision
>   
> A collision is the intersection of two objects attempting to occupy the same space. We use collision functions as a way to resolve two objects that cannot exist in the same space.


On Line 4, _`def update(delta_time):`_ updates each time a key is pressed or a button is clicked (these are called events). This method will continuously check for these events while the game is running.

> ### Delta_Time
>   
> The Delta Time argument is how we set the frequency and refresh rate of our game. The delta_time variable defines the amount of time that passes between the current frame and the previous frame. 

The Line 5 comment, _`# Check if Paul collides with the walls`_, explains that Lines 6-13 are going to check if Paul runs into any of the walls (on the top of the screen, bottom, left, or right). 

On Line 6, _`if MY.player.location.x < MY.wall_height:`_ checks to see if the current location of the player sprite is less than the maximum height from the dimensions of the wall. Because this code checks the X-axis, it's looking at the left side of the screen. In other words, Lines 6-7 make sure Paul doesn't run through the left wall.

On Line 7, _`MY.player.location.x = MY.wall_height`_ is run when the _`if`_ statment on Line 6 is true. It sets the player's location to the maximum height set by the dimensions of the wall (again, to make sure Paul doesn't go through the left wall).

On Line 8, _`if MY.player.location.x > WINDOW_WIDTH - MY.wall_height:`_ checks to see if the current location of the player sprite is greater than the width of the screen (minus the height from the dimensions of the wall). This makes sure Paul doesn't run through the right wall.

On Line 9, _`MY.player.location.x = WINDOW_WIDTH - MY.wall_height`_ is run if the _`if`_ statment on Line 8 is true, and it sets the player's location to the location that is the width of the window screen, minus the height of the wall.

On Line 10, _`if MY.player.location.y < MY.wall_height:`_ checks to see if the current location of the player sprite is less than the maximum height from the dimensions of the wall. This makes sure Paul doesn't run through the top wall (and go off the screen).

On Line 11, _`MY.player.location.y = MY.wall_height`_ is run when the _`if`_ statment on Line 10 is true, and it sets the player's location to the maximum height set by the dimensions of the wall.

On Line 12, _` if MY.player.location.y > WINDOW_LENGTH - (MY.wall_height + 15):`_ checks to see if the current location of the player sprite is greater than the length of the window, subtracted by the height of the wall plus 15. The extra amount of space (15 units) is added to make sure that Paul doesn't go through the bottom wall on the screen. The bottom wall pushes up a little higher from the bottom of the screen, because Paul can't overlap over some it, like he can on the top of the screen. (It would look like he's standing on the wall.)

On Line 13, _`MY.player.location.y = WINDOW_LENGTH - (MY.wall_height + 15)`_ is run when the _`if`_ statment on Line 12 is true, and it sets the player's location to the length of the window, subtracted by the height of the wall, plus 15. Again, we add the 15 units so that Paul doesn't stand on the bottom wall when he reaches the bottom of the screen.

On Line 15, we run the _`handle_pillar_collision()`_ function. When Paul runs into a pillar, the code in this function checks to see the location of Paul's sprite. The code for this function is stored in the **init.py** file.

On Line 18, _`if MY.player.collides_with_boss():`_ checks to see if Paul has collided with the Creeper, which is the boss. (Afterall, this game is called Boss Battle!) If Paul collides with the Creeper, then we run Lines 19-21.

If that statement is true, on Line 19, the _`player_pain_anim()`_ function runs, which displays the player's pain animation. In other words, if Paul runs into the Creeper, he gets hurt!

On Line 20, _`MY.player_health -= 1`_ subtracts one health from the player's current health, so if the player had been hit before, it would go down one more from that value. Paul loses some health!

On Line 21, _`MY.player_hitbox.active = False`_ allows the player time to recover and move away from the boss by removing the active hitbox for a few seconds. 

> ### Hitbox
>   
> A hitbox is a border in which some object exists regardless of what is displayed. We use hitboxes to determine collisions and attacks in Level 6 for pillar collision, boss collision and boss/player attack damage. 

On Line 24, _`if MY.player_dir == UP:`_ checks to see if the direction that the player is going is up.

On Lines 25-26, the code _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y - 20)`_ runs if the Line 24 statement is true. This code sets the hitbox in front of Paul when he is facing up. The reason why this code is on two lines, is so that it makes more sense when describing it in the book.

On Line 27, _`elif MY.player_dir == DOWN:`_ checks to see if the direction that the player is going is down. In other words, the player presses the down arrow to move Paul facing down on the screen.

On Lines 28-29, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 10, MY.player.location.y + 25)`_ runs if the Line 27 statement is true. It sets the hitbox for when the player goes down. Again, we have the code on two lines because it's a long line of code and didn't fit in the book (or in my text messages that were transferred into the book).

On Line 30, _`elif MY.player_dir == LEFT:`_ checks to see if the direction that the player is facing is to the left.

On Lines 31-32, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x - 20, MY.player.location.y)`_ runs if the Line 30 statement is true. It sets the hitbox for when the player faces or moves to the left.

On Line 33, _`elif MY.player_dir == RIGHT:`_ checks if the direction that the player is facing is to the right.

On Lines 34-35, _`MY.player_hitbox.location = pygame.math.Vector2(MY.player.location.x + 20, MY.player.location.y)`_ runs if the Line 33 statement is true. It sets the hitbox for when the player goes to the left. Again, we have the code on two lines so that it fits better in the book.

Line 37 includes the comment, _`# Reduce Creeper's health when he gets attacked`_. This describes Lines 38-40.

On Line 38, we run _`if MY.player_hitbox.active and MY.boss.collides_with_hitbox():`_ This statement checks to see if the Creeper has been attacked by Paul. It means Paul's melee attack (with his Laser Blade) has hit the Creeper.

On Line 39, _`MY.boss_health -= 1`_ runs after the Creeper is hit. Creeper's health goes down by 1. The symbol "_`-=`_" reduces the value of the variable (the total number) by the amount on the right (which is _`1`_ in this case). And then it updates the variable with the new value (which is one less). 

Note that the Cryptic Creeper has more health than your character (Paul Python). So the Creeper's health bar goes down more slowly than Paul's health bar.

On Line 40, _`MY.player_hitbox.active = False`_ makes it so that the Creeper can't hurt Paul while Paul is attacking him. This is so the projectiles don't hurt Paul repeatedly while he's hurting the Creeper.

Also, the player will want to run away from the Creeper after attacking him, so that the Creeper doesn't hit Paul with a plasma bolt.

**NEW CODE**: On Lines 42-55, you are going to write your own code to change the projectile path of the Creeper's plasma bolts. You'll make them shoot out in a square path instead. See the next section, "Write Your Own Code", for guidance.

Line 56 includes the comment, _`# Paul loses health if he collides with a projectile`_. This describes Lines 57-60.

On Line 57, you'll find the code _`if projectile.collides_with(MY.player):`_ It checks to see if Paul is hit by a projectile. If he is, then the program runs Lines 58-60.

On Line 58, the code _`MY.player_health -= MY.proj_damage`_ subtracts health from the player (Paul), after being hit by the projectile. The amount of health is stored in the _`MY.proj_damage`_ variable, so that it's easy to change that amount in one place. (The default amount of damage is set to _`0.1`_ in the **init.py** file.) The minus-equals symbol (_`-=`_) subtracts that amount from the variable on the left (_`MY.player_health`_) and then updates it to the new value. So, after this line runs, the _`MY.player_health`_ variable contains the new value of Paul's health, after the projectile hits him.

On Line 59, we run the _`player_pain_anim()`_ function, which displays the animation for when the player (Paul) is hit by a projectile. We define that function in the **init.py** file, which plays the correct animation, depending on which direction Paul is facing.

On Line 60, the code _`MY.player.hit = True`_ makes the player temporarily invincible once hit by the projectile. This code is used in the **init.py** file to run an _`if`_ block, which makes sure Paul has time to run away before he can be attacked again.

On Line 62, _`player_attack_update()`_ runs a function that's defined in the **init.py** file. The function includes an _`if`_ statement that checks to see if the player presses the spacebar. If so, it turns on the player's hitbox, so that Paul can attack, and it plays the attack animation while Paul attacks.

On Line 64, _`update_assets(delta_time)`_ updates all the animations and other information about the level, using the _`delta_time`_ variable, which keeps all the animations on the level in sync. The function is defined in the **init.py** file.

On Line 66, the _`check_win()`_ function checks to see if the player has won. If so, the game ends with the "You Win" overlay. The function is defined in the **init.py** file, and it contains _`if`_ statements that check whether the Creeper ran out of health.

On Line 68, the _`check_events()`_ function checks whether the boss attacks and whether you closed the game window. This function is also in the  **init.py** file, and it contains a _`for`_ loop with embedded _`if`_, _`elif`_, and _`else`_ statements.

Line 70 includes the comment, _`# Register the game states`_. This describes Lines 71-74.

Lines 71-74 register the different game states:
* On Line 71, _`Manager.register(sys.modules[__name__])`_ sets up the state machine for the current file, so that the game launches.

   > ### State Machine
   >   
   > A State Machine is a library of code designed to help implement states in our Python game. In our case, we are using the Manager object (defined in the init.py file) to help initialize a series of states that we can use in this level.

* On Line 72, _`Manager.register(GameOver)`_ moves the game into the Game Over state. This is the overlay on the screen that says, "Game Over" or "You Win." It times out after a few seconds, and the Play Again screen appears.
* On Line 73, _`Manager.register(PlayAgain)`_ opens the Play Again state, where the player can click "Click here to play again." This screen shows Paul playing the simulation (the game) on his tablet. paul says, "I'm starting to get better at this boss simulator! I'm going to be ready to take on the Cryptic Creeper!" The player can click anywhere on the screen to close the screen and open the starting screen again.
* On Line 74, _`Manager.register(Intro)`_ opens the Start Screen when the game loads. This screen includes some basic instructions and allows the player a time to prepare themself before they start the game. The player can click anywhere on the screen to start the game.

Line 76 includes the comment, _`# Run the game`_. This describes what Line 77 does.

On Line 77, _`Manager.run(SCREEN, WINDOW, BLACK, "CHALLENGE2")`_ opens a new window and runs the game!

# Write Your Own Code

Lines 43-60 make the projectiles follow a square path around the Creeper. You're going to write Lines 43-55.

Let's start by writing out Line 43:
* On Line 43, _**type**_ _`for`_ to start a _`for`_ loop. This is a continuous loop that could occur multiple times, for the number of projectiles on the screen. This means that the _`for`_ loop runs once for every projectile on the screen.
* Next, _**enter a space**_, and then _**write the variable**_ _`projectile`_ on the same line. This is going to cycle through and access all the elements in the _`MY.shield.projectiles`_ list, one at a time.
* _**Type**_ _`in MY.shield_projectiles`_ next. You're looking in the _`MY.shield.projectiles`_ list (also called an array) to process each projectile.
* Since this is a _`for`_ loop, to end the line, _**type in**_ a _`:`_ symbol (a colon).

Next, check out the comment on Line 44, _`#TODO: Write code to move the projectile to the right`_. This comment explains that Lines 45-46 (which you're about to write) will move the Cryptic Creeper's new projectile to the right, along the X axis.

Under the comment on Line 44, _**write the following**_ _`if`_ statement on Line 45:
*  _`if(projectile.location.x >= 320 and projectile.location.x < 480 and projectile.location.y == 240):`_

Line 45 is an _`if`_ statement that checks if the projectile is in place to be moved to the right. First, it looks at the range for the x-axis. In this case, the projectile location needs to be greater than or equal to _`320`_ for the x-position. You wrote _`projectile.location.x >= 320`_ in the parentheses, followed by the _`and`_ operator. The projectile's x-position would also have to be less than _`480`_, so you wrote _`projectile.location.x < 480`_ next, followed by the _`and`_ operator. Finally, for this _`if`_ statement, the y-position needs to be equal to _`240`_, so you wrote at the end of the line, _`projectile.location.y == 240):`_ 

**Note**: Do not forget to put your parameters in parentheses, after the _`if`_ statement. Then, make sure to add a colon at the end of the line, after the closing parenthesis.

On Line 46:
* Remember to _**indent to the right**_ if it isn't done yet, so the new line begins further to the right than Line 45. This is because Line 46 is the code that runs if the _`if`_ statement on Line 45 is true.
* _**Type in**_ _`projectile.location.x += MY.projectile_velocity`_ to add the projectile velocity to the location of the projectile on the x-axis. 

You took the velocity of the player's projectile, which is held in the _`MY.projectile_velocity`_ variable, and then you added it to the value of the _`projectile.location.x`_ variable. The _`+=`_ operator takes the most recent value of the velocity variable and adds that to x-position variable to update the x-position variable with the new value. This is what moves the Creeper projectile to the right.

Next, check out the code comment on Line 47, _`#TODO: Write code to move the projectile down`_. This is the code that you're about to write on Lines 48-49.

Below the code comment on Line 47 (at the same indentation level as Line 47), _**write the code**_ for Line 48:
* _`elif(projectile.location.x == 480 and projectile.location.y >= 240 and projectile.location.y < 400):`_

On Line 48, you started a nested _`elif`_ loop, which stands for "else-if". It presents an alternative _`if`_ statement, if the first condition (on Line 45) isn't true. This statement checks if the projectile is ready to be moved down. In this case, the projectile's location needs to be equal to _`480`_ for the x-position. The projectile's y-position would have to be greater than or equal to _`240`_. And finally, for this _`elif`_ statement, the y-position will also need to be less than _`400`_. If these conditions are true (Line 48), then Line 49 runs (which you'll write next).

**Note**: Do not forget to use parentheses after the _`elif`_ conditional statement, and be sure to add a colon at the end of the line, after the end parenthesis.

On Line 49: 
* Remember to _**indent first**_. Line 49 needs to be indented to the right of Line 48, because it's inside the _`elif`_ block. 
* _**Type in the code**_ that adds the projectile velocity to the y location of the projectile: _`projectile.location.y += MY.projectile_velocity`_

This is very similar to Line 46, but you replace the _`x`_ coordinate with the _`y`_ coordinate in the projectile variable name.

If the Line 48 _`elif`_ statement is true, then Line 49 adds the projectile velocity to the location of the projectile on the y-axis. As the code comment on Line 47 describes, Line 49 moves Creeper's projectile down the screen. 

Check out the code comment on Line 50, _`#TODO: Write code to move the projectile to the left`_. This describes what Lines 51-52 are going to do.

On Line 51, _**type in**_ a similar _`elif`_ statement (at the same indentation level as Line 50):
* _`elif(projectile.location.x <= 480 and projectile.location.x > 320 and projectile.location.y == 400):`_

This _`elif`_ statement checks if the projectile is ready to be moved to the left. Don't forget to include the colon at the end of this _`elif`_ statement!

On Line 52, _**indent to the right**_. You're going to subtract the projectile velocity from the location of the projectile on the x-axis. _**Type this code**_:
* _`projectile.location.x -= MY.projectile_velocity`_

Similarly, the _`-=`_ operator subtracts the value of the _`MY.projectile_velocity`_ variable from the _`projectile.location.x`_ variable and saves it back into the _`projectile.location.x`_ variable. This is what moves Creeper's projectile to the left.

Check out the code comment on Line 53, _`#TODO: Write code to move the projectile up`_. This describes the code that you'll write on Lines 54-55.

On Line 54, you're going to start our final nested _`elif`_ statement, which checks if the projectile is ready to be moved up. _**Type in the code**_:
* _`elif(projectile.location.x == 320 and projectile.location.y > 240 and projectile.location.y <= 400):`_

In this case, the projectile needs to be equal to _`320`_ for the x-position. The projectile's y-position would have to be greater than _`240`_. Finally, for this _`elif`_ statement, the y-position will also need to be less than or equal to _`400`_. The code is checking to see if the projectile is in place in order to move it up and complete the square path that it takes. Be sure to end the line with a colon!

Line 55 runs if Line 54 is true. You'll subtract the projectile velocity from the location of the projectile on the y-axis. On Line 55, _**indent to the right**_, and then _**type in this code**_:
* _`projectile.location.y -= MY.projectile_velocity`_

Line 55 is what moves Creeper's projectile up and completes the square path! 

You did it! It's time to run your code, and make sure it works!

If you're playing the game, one strategy is to hang out in a section of the screen (like to the lower left of the Creeper), and then when the Creeper fires a projectile at you, you dodge it (like going to the right), then go up and hit the Creeper a few times with your melee weapon (Paul's Laser Blade). Then run away again (dodge left) and get back in position to wait for Creeper to attack again. In Challenge 2, you also have the challenge of this new projectile moving around the Creeper in a square path. So, you'll likely just have to wait longer before you can go in to strike the Creeper. You might need to dodge once or twice without moving up (just go to the right and back into position on the left, for example), before you see an opening to go up and attack the Creeper.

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