
![Intelli_Avatar_4](https://github.com/CodaKids/Python1/assets/127263132/997acac0-cfcb-413f-b4f4-d2d208c0c15d)

_**Intelli-Scents** added this page on March 14, 2023_

<br/>

Let's begin your second challenge for Level 5!

You are going to write code that will add batteries to the game. Paul collects the batteries to regain his health!

To find the Level 5 Challenge 2 code template, open the **Level 5** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [CreeperChase_Challenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level5/Challenges/Challenge2/CreeperChase_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#write-your-own-code)

# Explaining the Code

On Line 2, _`from init import *`_, initializes the program (init). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 5, _`def update(delta_time):`_ updates each time a key is pressed or a button is clicked (these are called an events). This method will continuously check for these events while the game is running.

On Line 6, _`for event in pygame.event.get():`_ starts a for loop that runs for every event in the pygame file.

On Line 7, the statement _`if event.type == pygame.QUIT:`_ checks if the player has clicked to close the game window.

If the _`if`_ statement from Line 7 is true, the _`stop()`_ method (on Line 8) closes the game window.

On Line 9, _`elif key_down(event, " ") and (MY.grounded or MY.level_num > 3):`_ checks compound conditions. (A "compound condition" is when there are multiple conditions grouped together nested in a single _`if`_ statement.) It checks if the spacebar has been pressed and if the player is on the ground (_`MY.grounded`_), or if the player is currently on level 4 or higher (_`MY.level_num > 3`_). 

On Line 10, _`MY.player.velocity.y = -700`_ makes Paul fall until the player presses the spacebar for Paul to fly upward.

On Line 11, the statement _`MY.grounded = False`_ sets the _`MY.grounded`_ variable to the Boolean _`False`_, which tells the program that Paul is no longer on the ground. This will affect the animations and Paul's velocity later on in the code.

On Line 12, we're calling the method _`jetpack_up_animation()`_ to animate Paul flying upward.

On Line 14, _`if key_held_down(pygame.K_LEFT):`_ checks if the left arrow key has been pressed.

On Line 16, _`MY.player.velocity.x = max(MY.player.velocity.x - PLAYER_ACCEL, -PLAYER_MAX_SPEED)`_ sets Paul's velocity when he is moving to the left. We're setting the X velocity to the maximum of Paul's current velocity minus his acceleration, or to Paul's max speed. Basically, this sets a limitation so that Paul doesn't run too fast to the left.

On Line 18, _`MY.player.sprite = MY.paul_run_left`_ sets Paul's sprite to a new animation, which shows Paul running to the left.

On Line 20, key presses are checked again. The statement _`elif key_held_down(pygame.K_RIGHT):`_ checks to see if it the player is holding down the right arrow button.

On Line 22, the code _`MY.player.velocity.x = min(MY.player.velocity.x + PLAYER_ACCEL, PLAYER_MAX_SPEED)`_ sets Paul's velocity when he is moving to the right. This is similar to Line 16, where it limits how fast Paul moves, but this time it's for Paul moving to the right instead of to the left.

On Line 24, _`MY.player.sprite = MY.paul_run_right`_ is almost exactly like Line 18, but this time we set Paul's sprite to the animation that shows Paul running to the right.

On Line 25, we have an _`else:`_ statement. The _`else:`_ block runs if no keys have been pressed.

On Line 26, we check if Paul is currently on the ground with the `if MY.grounded:` statement. If Paul's on the ground, the program runs Lines 28-33.

On Line 28, _`if MY.player.velocity.x > 0:`_ checks Paul's X-axis speed, to see if he's moving to the right. If so, then Lines 29-30 run, where it slows Paul down and then runs the right-facing idle animation.

On Line 29, the variable `_MY.player.velocity.x`_ is Paul's speed when he is moving to the right. It is set to _`max(0, MY.player.velocity.x - PLAYER_DECEL)`_, which slows Paul down so that he stops moving.

On Line 30, Paul's sprite is set to show the right-facing idle animation by making _`MY.player.sprite = MY.paul_idle_right`_.

Line 31 is just like Line 28, but with a `<` rather than a `>`. We check if Paul is moving to the left. Also, note that this is an _`elif`_ statement, which runs if Line 28 isn't true.

One Line 32, we set the velocity of Paul to be idle in a similar way as we did on Line 29, but with some key changes. The variable _`MY.player.velocity.x`_ is the same, but this time is set equal to _`min(0, MY.player.velocity.x + PLAYER_DECEL)`_ instead. The key differences between this line and 29 is _`min`_ rather than _`max`_ is us, and _`PLAYER_DECEL`_ is added rather than subtracted. 

This is to slow Paul down and stop him, when he's facing to the right.

On Line 33, we set Paul's _`MY.player.sprite`_ variable to the _`MY.paul_idle_left`_ variable, which switches Paul into the idle animation.

On Line 35, this _`else:`_ statement means Paul is falling and not yet on the ground.

On Line 36, _`if MY.player.velocity.x > 0:`_ checks if Paul is facing the right while he's falling.

On Line 37, which is almost identical to line 29, we have this statement:

> _`MY.player.velocity.x = max(0, MY.player.velocity.x - PLAYER_AIR_DECEL)`_

The only difference between the two lines is that the _`PLAYER_AIR_DECEL`_ variable is used rather than _`PLAYER_DECEL`_ variable. That's because we're tracking and controlling the velocity of Paul falling while he's in the air!

On Line 38, _`elif MY.player.velocity.x < 0:`_ checks if Paul is facing to the left, like Line 31 does.

Line 39 is like Line 32, except it replaces the _`PLAYER_DECEL`_ variable with the _`PLAYER_AIR_DECEL`_ variable, which makes this statement: 

> _`MY.player.velocity.x = min(0, MY.player.velocity.x + PLAYER_AIR_DECEL)`_

It controls Paul's velocity while he is falling and facing to the left.

On Line 42, the _`if not MY.grounded:`_ statement runs if Paul is not on the ground. This is when he is jumping or flying.

On Line 43, `if MY.player.velocity.x > 0:` is used to check if Paul is facing to the right, exactly like it is on Lines 28 and 36.

On Line 44, Paul's jetpack animation displays, where he is facing the right. This animation is set with the code: `MY.player.sprite = MY.paul_jetpack_right`

On Line 45, _`elif MY.player.velocity.x < 0:`_ checks if Paul is facing to the left, like on Lines 31 and 38.

Line 46 displays the jet pack animation where Paul is facing to the left. The animation is set with this statement: _`MY.player.sprite = MY.paul_jetpack_left`_

On Line 49, the game's gravity is calculated and set using this statement: _`MY.player.velocity.y = min(MY.player.velocity.y + GRAVITY_ACCEL, PLAYER_TERMINAL_VEL)`_

Line 52 is the first statement that starts the block of code that checks for hazard collision. The code _`for hazard in MY.hazards:`_  runs a loop that checks through all the hazards in the level to see whether Paul has run into one of them.

On Line 53, _`if MY.player.collides_with(hazard):`_ is the statement that checks if Paul has touched a hazard tile while he moves through the level.

If Line 53 is true, then Line 54 reduces Paul's health by 2. This is done by the _`MY.player_health -= 2`_ statement.

Line 55 checks to see if Paul's health has reached zero with the _`if MY.player_health <= 0:`_ statement.

Line 56 restarts the level with the method _`restart_level(MY.level_num)`_ if Paul's health has gone down to _`0`_.

On Line 57, the _`else:`_ block runs if Paul's health is greater than _`0`_ after he collides with a hazard tile.

On Line 58, to show that Paul is hurt after running into a hazard tile, this code displays his pain animation:

> _`MY.player.sprite = MY.paul_pain_right`_

On Line 59, _`MY.player.location = MY.player_start_position`_ moves Paul into his start position.

On Line 60, Paul's velocity is reset with the _`MY.player.set_velocity(0, 0)`_ statement. In other words, Paul stops moving!

**NEW CODE:** On Line 63, you will write a loop that checks every battery. See the next section, "Write Your Own Code," for some guidance. 

**NEW CODE:** On Line 64, you will write code that checks if Paul has hit one of the floating batteries. See the next section, "Write Your Own Code," for some guidance.

**NEW CODE:** On Line 65, you will write code that removes a battery that Paul has hit from the level. See the next section, "Write Your Own Code," for some guidance.

**NEW CODE:** On Line 66, you will write code that increase Paul's health points. See the next section, "Write Your Own Code," for some guidance.

On Line 69, the movement and animations of Paul are updated with the method `MY.player.update(delta_time)` which uses `delta_time` as a parameter to keep all the updates in sync.

On Line 72, the boolean `touching = False ` before checking for wall collisions. Later on, if Paul does collided with a wall, this boolean will be set to True.

On Line 73, `for wall in MY.walls: `is a loop that checks each wall in the current level.

On Line 74, if a player collides with any wall, it is caught by the statement `if MY.player.collides_with(wall):`.

On Line 75, `if MY.player.collision[DOWN]:` checks to see if Paul is moving downward when he collided with the wall. If he has, Line 73-75 will run.

On Line 76, the `snap_to_object_y(wall, DOWN)` method is used on `MY.player`, which makes Paul land on the floor.

On Line 77, Paul's vertical speed `MY.player.velocity.y = 0` to stop him from falling further.

On Line 78, to note than Paul is now on the ground and touching a tile, two corresponding booleans are set to true. This makes the statement `MY.grounded = touching = True`.

On Line 79, `if MY.player.collision[LEFT]:` checks if Paul has hit a wall on the left.

On Line 80, `MY.player.snap_to_object_x(wall, LEFT)` put's Paul's sprite to the left of the wall he hit.

On Line 81, Paul's speed while moving horizontally is set to 0 to stop him from moving through the wall with the code `MY.player.velocity.x = 0`.

On Line 82, the boolean `touching = True` so that the game knows Paul has hit a wall.

On Line 83, if `MY.player.collision[RIGHT]:` checks if Paul had collided on a wall to his right.

On Line 84, is just like Line 80 but with a different parameter, which is `RIGHT` instead of `LEFT`. `MY.player.snap_to_object_x(wall, RIGHT)` places Paul's sprite to the right of a wall when he runs into it.

On Line 85, `MY.player.velocity.x = 0` sets his horizontal movement speed to 0 so that he does not move through the wall that he just collided with.

On Line 86, since Paul has now touched a wall, the boolean `touching = True` so that the game knows what' just happened.

On Line 87, `if MY.player.collision[UP]:` checks if Paul has hit a tile above him. 

On Line 88, like with the other collisions, it Paul has hit the wall above the function `MY.player.snap_to_object_y(wall, UP)` is used to snap him into place on the ceiling.

On Line 89, `MY.player.velocity.y = 0` makes sure Paul is no longer moving and doesn't go through the wall above him.

On Line 90, like when Paul collides with any other wall, `touching = True` so that the program can handle his movement and animations accordingly.

On Line 91, if the `touching` boolean is `False` it will enter the `if not touching:` code block.

On Line 92, `MY.grounded = False` is set if he has not collided with anything, meaning he is in the air and not touching the ground.

On Line 95, `if MY.player.collides_with(MY.exit_portal):` checks if Paul has collided with the exit portal to move to the next level or win the game.

On Line 96, the if statement `if MY.level_num >= 1 and MY.level_num < 6:` check if the current level is between 1 and 5. If the level is 1-5, then Paul will move to the next level.

On Line 98, To move to the next level, first the variable `MY.level_num` is increased by one by setting it `= MY.level_num + 1`.

On Line 99, Then the level name is increased by one as well, by writing `level_name_as_string = 'Level' + str(MY.level_num)`.

On Line 100, the variable `tilemap` is the layout of the level and is loaded by using the `read_file()` function. This function has the file location as its parameter to load and read a file. In this case the parameter is `"Assets/" + level_name_as_string + ".txt"`.

On Line 101, the function `load_level(tilemap)` takes the level information stored in `tilemap` and updates the game to show this new level.

On Line 102, if Paul is currently on the last level, number 6, and has collided with the exit portal he has won the game. We check the level number is 6 with the statement `elif MY.level_num == 6:`.

On Line 104, the function `change(2)` shows the Win screen.

On Line 107, the function `update_level(delta_time)` updates all the animations and other information about the level according to `delta_time` which keeps all the animations on the level in sync.

On Line 110, `Manager.register(sys.modules[__name__])` registers the name of the current file and stores that in the manager module. This file runs the main game.

On Line 111, `Manager.register(Lose)` registers the game state when the player loses the game.

On Line 112, `Manager.register(Win)` registers the game state when the player wins the game.

On Line 115, `Manager.run(SCREEN, WINDOW, BLUE, "CHALLENGE2")` runs the game, with "CHALLENGE2" as one of the parameters so that it knows which challenge of Level 5 to run.

# Write Your Own Code

On Line 63, you want to see if the general class of batteries is in the player's batteries (batteries are what increase Paul's health points). Since this is a continuous loop while this is true, you want to make it a _`for`_ loop. Then, using the general class _`battery`_ and the preposition of _`in`_, you will want to connect that to the player's batteries which is represented by _`MY.batteries:`_. Do not forget the colon at the end since it is a "for" loop.

On Line 64, you will write write a nested _`if`_ statement that checks to see if the player has collided with the battery. You will want to use the _`MY.player`_ function and connect that to the function that represents the collision with the battery _`collides_with(battery):`_ by using a _`.`_ between those two parts. Do not forget the colon at the end since it is an "if" statement.

On Line 65, if Paul has hit a battery then it will be removed from _`MY.batteries`_ with the function _`remove()`_. Like Line 64, _`battery`_ will be the parameter in this function. So in this case, you will want to use the _`.`_ to once again combine the two parts which is the _`MY.batteries`_ and the _`remove(battery)`_ since it one continuous path to see if this statement is true. 

On Line 66, you will write code to increase Paul's health by 1. Paul's health is the variable _`MY.player_health`_ and you can add to his health by using _`+=`_ and then _`1`_ since you are increasing his health by 1.

# The Final Code

I included a solution file for Level 5: Creeper Chase Challenge 2. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Creeper Chase Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level5/CreeperChase_Challenge2_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!


# Next Steps

Next, you can take on the other challenge to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the other Challenge!

**[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1):** If you haven't taken this challenge yet, in this one, you're going to write code that will add a time limit for 45 seconds for each stage of the game.

**[Bonus Challenge](https://github.com/CodaKids/Python1/wiki/Level-5:-Bonus-Challenge):** In this extra challenge, you'll see how to make your own levels for Paul to run and jump (and fly) through! Practice your game design skills!

## More Level 5 Resources

* **[Level 5: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-5:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 5: Rewards](https://github.com/CodaKids/Python1/wiki/Level-5:-Rewards)** - If you completed the Creeper Chase program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

* **[Level 5: Creeper Chase: All Online Articles](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)** - Return back to the main Level 5 page, with all our online resources!

## Level 6

After you're completely done with Level 5 (did you do the challenges?), then it's time to move on to Level 6! While you read through Level 6 in your book, you can check out the resources from Paul Python, as he teaches you how to build the Boss Battle program:

* [Level 6: Boss Battle - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-6:-Boss-Battle:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase!

-- 