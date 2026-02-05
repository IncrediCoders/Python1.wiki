
![Intelli_Avatar_2](https://github.com/CodaKids/Python1/assets/127263132/b6efdacd-79a5-43bd-b1a3-a38b521fa5a4)


_**Intelli-Scents** added this page on March 14, 2025_

<br/>

Let's begin your first challenge for Level 5!

You are going to write code that will add a time limit for 45 seconds for each stage of the game!

To find the Level 5 Challenge 1 code template, open the **Level 5** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [CreeperChase_Challenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level5/Challenges/Challenge1/CreeperChase_Challenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1#write-your-own-code)

# Explaining the Code

On Line 2, _`from init import *`_ initializes the program (by importing the code from the **init.py** file). This includes code that imports other modules. It sets variables for colors, directions, and the time limit. It creates classes and functions for pressing and holding the keyboard keys, drawing shapes on the screen, getting the image files from the Assets folder, and a lot more! It also sets up the window and game screen for the Creeper Chase game. It loads the levels and tile images. This _`import`_ statement allows you to use all the **`init.py`** code in your **CreeperChase_Challenge1.py** file, for the rest of your program.

**NEW CODE:** On Line 5, you are going to write your own code to set the timer for 45 seconds. See the next section, "Write Your Own Code", for guidance. 

On Line 10, _`def update(delta_time):`_ updates each time a key is pressed or a button is clicked (these are called _events_). This function will continuously check for these events while the game is running. 

In Python, the keyword _`def`_ creates (or defines) a named function object, stores it in memory, defines the function's parameters, defines the function's body (the code that runs when you call it), and allows you to reuse the code anywhere in your program.

On Line 11, _`for event in pygame.event.get():`_ starts a _`for`_ loop that runs for every event in the Pygame file.

On Line 12, the statement `if event.type == pygame.QUIT:` checks if the player has clicked the X in the corner (on Windows) to close the game window. 

On Line 13, if the _`if`_ statement above it is true (if the player clicks the exit button on the window), then the _`stop()`_ function closes the game window.

On Line 14, _`elif key_down(event, " ") and (MY.grounded or MY.level_num > 3):`_ checks three conditions. It checks if the spacebar has been pressed and if the player is on the ground (_`MY.grounded`_) or if the current level (or stage) is 4 or higher (_`MY.level_num > 3`_). Basically, this checks if Paul has jumped or has flown (in stages 4-6).

On Line 15, _`MY.player.velocity.y = -700`_ allows Paul to use his jetpack to jump. The _`-700`_ number is the distance of the jump.

On Line 16, `MY.grounded = False` lets the program know that Paul is no longer on the ground. This will affect the animations and Paul's velocity later on in the code.

On Line 17, the function _`jetpack_up_animation()`_ animates Paul's jetpack while he's moving through the air.

On Line 19, _`if key_held_down(pygame.K_LEFT):`_ checks if the user presses the Left arrow key. Obviously, the user is doing this to move Paul to the left.

On Line 21, the code _`MY.player.velocity.x = max(MY.player.velocity.x - PLAYER_ACCEL, -PLAYER_MAX_SPEED)`_ sets Paul's velocity when he is moving to the left. Paul's velocity is a combination of his acceleration and max speed to determine how fast he's moving.

On Line 23, _`MY.player.sprite = MY.paul_run_left`_ sets Paul's sprite to the animation that shows Paul running to the left.

On Line 25, key presses are checked again, this time to see if it the user is pressing the Right arrow. The statement _`elif key_held_down(pygame.K_RIGHT):`_ is an _`elif`_ statement, which means that it's the next _`if`_ statement in a sequence of checking conditions. In other words, if the player is pressing the Left arrow key (Line 19), then we set Paul's velocity to the left (Line 21), and we change his animation sprite to show him running to the left. Else if (or _`elif`_) the user presses the Right arrow key, then we run Lines 26-29. 

On Line 27, the code _`MY.player.velocity.x = max(MY.player.velocity.x - PLAYER_ACCEL, -PLAYER_MAX_SPEED)`_ sets Paul's velocity when he is moving to the right.

On Line 29, _`MY.player.sprite = MY.paul_run_right`_ is almost exactly like Line 23; this time we set Paul's sprite to show the animation of him running to the right instead.

On Line 30, we have an _`else:`_ statement, which runs if the user doesn't press the Left or Right arrow keys. As you'd expect, the code on Lines 31-44 are going to slow Paul down and stop him. And then the program will play an idle animation for Paul.

On Line 31, we check if Paul is currently on the ground with the _`if MY.grounded:`_ statement.

On Line 33, _`if MY.player.velocity.x > 0:`_ checks if Paul is idle and facing the right while on the ground.

On Line 34, the variable _`MY.player.velocity.x`_ is Paul's speed when he is moving to the right. It is set to _`max(0, MY.player.velocity.x - PLAYER_DECEL)`_ to stop Paul from moving.

On Line 35, _`MY.player.sprite = MY.paul_idle_right`_ sets Paul's sprite to the right-facing idle animation.

On Line 36, which is similar to Line 33 but with a _`<`_ rather than a _`>`_, we check if Paul is idle and facing the left: _`elif MY.player.velocity.x < 0:`_

One Line 37, we set the velocity of Paul to be idle in a similar way as we did on Line 34, but with some key changes. The variable _`MY.player.velocity.x`_ is the same, but this time it's set equal to _`min(0, MY.player.velocity.x + PLAYER_DECEL)`_ instead. The key differences between this line and Line 34 is _`min`_ rather than _`max`_ is used, and _`PLAYER_DECEL`_ is added rather that subtracted. These changes are for stopping Paul as he moves to the left (rather than to the right, like on Line 34).

On Line 38, Paul's _`MY.player.sprite`_ variable is set to face the left and include an idle animation. The variable is set to be equal to the value of the _`MY.paul_idle_left`_ variable.

On Line 40, this _`else:`_ statement means that Paul is falling and not yet on the ground.

On Line 41, `if MY.player.velocity.x > 0:` checks if Paul is facing the right, like Line 33 does.

On Line 42, which is almost identical to line 32, `MY.player.velocity.x = max(0, MY.player.velocity.x - PLAYER_AIR_DECEL)`. The only difference between the two lines is that `PLAYER_AIR_DECEL` is used rather than `PLAYER_DECEL`.

On Line 41, `if MY.player.velocity.x < 0:` checks if Paul is facing the right, like Line 34 does.

On Line 42, is like 35, except it replaces `PLAYER_DECEL` with `PLAYER_AIR_DECEL`, making the statement `MY.player.velocity.x = min(0, MY.player.velocity.x + PLAYER_AIR_DECEL)`.

On Line 45, the `if not MY.grounded:` statement is entered if Paul is not on the ground (so when he is jumping or flying).

On Line 46, `if MY.player.velocity.x > 0:` is used to check if Paul is facing right, exactly like it is on Lines 31 and 39.

On Line 47, Paul's jetpack animation where he is facing the right is set by writing `MY.player.sprite = MY.paul_jetpack_right`.

On Line 48, `elif MY.player.velocity.x < 0:` sees if Paul is facing the left, like Lines 34 and 41 do.

On Line 49, the animation for left hand jetpack movement is set with the statement `MY.player.sprite = MY.paul_jetpack_left`.

On Line 52, the game's gravity is calculated and set using the statement `MY.player.velocity.y = min(MY.player.velocity.y + GRAVITY_ACCEL, PLAYER_TERMINAL_VEL)`. 

On Line 57, there is the first statement that starts the block of code that checks for hazard collision. It is `for hazard in MY.hazards:` which loops through all hazards in the level to see whether Paul has run into them.

NOTE: Lines 58-65 will get redone to be like the Level 5 Main game (removing Lines 59-62 and expanding on the others to include code comments).

On Line 56, `if MY.player.collides_with(hazard):` is the specific statement that checks if Paul has touched a hazard tile while moving through the level.

On Line 57, if the if statement above is true, Paul's health will be reduced by 1. This is done by `MY.player_health -= 1`.

On Line 58, checks to see if Paul's health has reached zero with the statement `if MY.player_health == 0:`.

On Line 59, restarts the level with the method `restart_level(MY.level_num)` if Paul's health has gone down to 0.

On Line 60, the `else:` block is entered if Paul's health is greater than 0 after running into a hazard tile.

On Line 61, to show that Paul is hurt after running into a hazard tile, his pain animation is played with the code `MY.player.sprite = MY.paul_pain_right`.

On Line 62, `MY.player.location = MY.player_start_position` moves Paul back to the entrance portal of the current level to try the level again.

On Line 63, Paul's velocity is reset with `MY.player.set_velocity(0, 0)`.

On Line 66, the movement and animations of Paul are updated with the method `MY.player.update(delta_time)` which uses `delta_time` as a parameter to keep all the updates in sync.

On Line 69, the boolean `touching = False ` before checking for wall collisions. Later on, if Paul does collided with a wall, this boolean will be set to True.

On Line 70, `for wall in MY.walls: `is a loop that checks each wall in the current level.

On Line 71, if a player collides with any wall, it is caught by the statement `if MY.player.collides_with(wall):`.

On Line 72, `if MY.player.collision[DOWN]:` checks to see if Paul is moving downward when he collided with the wall. If he has, Line 73-75 will run.

On Line 73, the `snap_to_object_y(wall, DOWN)` method is used on `MY.player`, which makes Paul land on the floor.

On Line 74, Paul's vertical speed `MY.player.velocity.y = 0` to stop him from falling further.

On Line 75, to note than Paul is now on the ground and touching a tile, two corresponding booleans are set to true. This makes the statement `MY.grounded = touching = True`.

On Line 76, `if MY.player.collision[LEFT]:` checks if Paul has hit a wall on the left.

On Line 77, `MY.player.snap_to_object_x(wall, LEFT)` put's Paul's sprite to the left of the wall he hit.

On Line 78, Paul's speed while moving horizontally is set to 0 to stop him from moving through the wall with the code `MY.player.velocity.x = 0`.

On Line 79, the boolean `touching = True` so that the game knows Paul has hit a wall.

On Line 80, if `MY.player.collision[RIGHT]:` checks if Paul had collided on a wall to his right.

On Line 81, is just like Line 77 but with a different parameter, which is `RIGHT` instead of `LEFT`. `MY.player.snap_to_object_x(wall, RIGHT)` places Paul's sprite to the right of a wall when he runs into it.

On Line 82, `MY.player.velocity.x = 0` sets his horizontal movement speed to 0 so that he does not move through the wall that he just collided with.

On Line 83, since Paul has now touched a wall, the boolean `touching = True` so that the game knows what' just happened.

On Line 84, `if MY.player.collision[UP]:` checks if Paul has hit a tile above him. 

On Line 85, like with the other collisions, it Paul has hit the wall above the function `MY.player.snap_to_object_y(wall, UP)` is used to snap him into place on the ceiling.

On Line 86, `MY.player.velocity.y = 0` makes sure Paul is no longer moving and doesn't go through the wall above him.

On Line 87, like when Paul collides with any other wall, `touching = True` so that the program can handle his movement and animations accordingly.

On Line 88, if the `touching` boolean is `False` it will enter the `if not touching:` code block.

On Line 89, `MY.grounded = False` is set if he has not collided with anything, meaning he is in the air and not touching the ground.

**NEW CODE:** On Line 92, you will write code to make the timer count down. See the next section, "Write Your Own Code," for some guidance.

**NEW CODE:** On Line 95, you will write code that checks if the timer has reached 0 and has run out. See the next section, "Write Your Own Code," for some guidance.

**NEW CODE:** On Line 96, you will show the lose screen if the timer has run out. See the next section, "Write Your Own Code," for some guidance.

On Line 99, `if MY.player.collides_with(MY.exit_portal):` checks if Paul has collided with the exit portal to move to the next level or win the game.

On Line 100, the if statement `if MY.level_num >= 1 and MY.level_num < 6:` check if the current level is between 1 and 5. If the level is 1-5, then Paul will move to the next level.

On Line 102, To move to the next level, first the variable `MY.level_num` is increased by one by setting it `= MY.level_num + 1`.

On Line 103, Then the level name is increased by one as well, by writing `level_name_as_string = 'Level' + str(MY.level_num)`.

On Line 104, the variable `tilemap` is the layout of the level and is loaded by using the `read_file()` function. This function has the file location as its parameter to load and read a file. In this case the parameter is `"Assets/" + level_name_as_string + ".txt"`.

On Line 105, the function `load_level(tilemap)` takes the level information stored in `tilemap` and updates the game to show this new level.

**NEW CODE:** On Line 107, you will write code that resets the timer to be at 45 seconds again. See the next section, "Write Your Own Code," for some guidance.

On Line 108, if Paul is currently on the last level, number 6, and has collided with the exit portal he has won the game. We check the level number is 6 with the statement `elif MY.level_num == 6:`.

On Line 110, shows the Win screen with the same function you used before on Line 96 to show the Lose screen. This time the parameter is `2`, making the function `change(2)`.

On Line 113, the function `update_level(delta_time)` updates all the animations and other information about the level according to `delta_time` which keeps all the animations on the level in sync.

On Line 116, `Manager.register(sys.modules[__name__])` registers the name of the current file and stores that in the manager module. This file runs the main game.

On Line 117, `Manager.register(Lose)` registers the game state when the player loses the game.

On Line 118, `Manager.register(Win)` registers the game state when the player wins the game.

On Line 121, `Manager.run(SCREEN, WINDOW, BLUE, "CHALLENGE1")` runs the game, with "CHALLENGE1" as one of the parameters so that it knows which challenge of Level 5 to run.

# Write Your Own Code

On Line 5, you are going to make the timer last 45 seconds. The timer variable is _`MY.timer`_ and you will want to make it equal (_`=`_) to 45 seconds which the timing in seconds is implied, so you can just write _`45`_.

On Line 92, you are going to write code that makes the timer count down. This is done by using _`-=`_ to subtract _`delta_time`_ from the timer variable which is represented by _`MY.timer`_. However, since _`delta_time`_ is being subtracted, you want to put that at the end after the _`-=`_. The variable _`delta_time_` is another word for milliseconds.

On Line 95, you will write an if statement that checks if the timer has reached 0. To do this, you first want to start with _`if`_ since it is an "if" statement. Next, you want to check if the player's timer: _`MY.timer`_ is less than or equal to (_`<=`_) zero (_`0`_). Make sure to add a colon at the end of the line after the 0 since it is an "if" statment.

On Line 96, you will write the same function that is on Line 110. Line 110 shows the win screen, but here you will show the lose screen. This is done by using the same _`change()`_ parameter but instead of the 2 for winning, you will use _`1`_ since this is for the losing screen.

On Line 107, you will write code that resets the timer to be at 45 seconds again. Look back at Line 5 where you set the _`MY.timer`_ variable equal to _`45`_, do the same thing for this line.

# The Final Code

I included a solution file for Level 5: Creeper Chase Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Creeper Chase Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level5/CreeperChase_Challenge1_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!


# Next Steps

Next, you can take on the other challenge to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the other Challenges!

**[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2):** In this challenge, you are going to add batteries to the game. Paul collects the batteries to regain his health.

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