
![Intelli_Avatar_4](https://github.com/CodaKids/Python1/assets/127263132/997acac0-cfcb-413f-b4f4-d2d208c0c15d)

_**Intelli-Scents** added this page on March 14, 2025_

<br/>

Let's begin your second challenge for Level 5!

You are going to write code that will add batteries to the game. Paul collects the batteries to regain his health!

To find the Level 5 Challenge 2 code template, open the **Level 5** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [CreeperChase_Challenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level5/Challenges/Challenge2/CreeperChase_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#write-your-own-code)

# Explaining the Code

On Line 2, _`from init import *`_ initializes the program (using the **init.py** file). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

> ### Delta_Time
>   
> The Delta Time argument is how we set the frequency and refresh rate of our game. The delta_time variable defines the amount of time that passes between the current frame and the previous frame. 

On Line 5, _`def update(delta_time):`_ updates each time a key is pressed or a button is clicked (these are called events). This method will continuously check for these events while the game is running.

> ### Update
>   
> The update function in Pygame is how we refresh the game window display. Any action by the player needs to be recorded so the game can respond accordingly. In this case, the window display will update and register a movement based on the refresh rate, delta_time.

> ### For
>   
> The For keyword allows the user to repeat the sequence of code in its block. In this case, the for loop allows us to access the keyboard events captured by Pygame.

On Line 6, _`for event in pygame.event.get():`_ starts a _`for`_ loop that runs for every event in the Python file.

On Line 7, the statement _`if event.type == pygame.QUIT:`_ checks if the player has clicked to close the game window.

If the _`if`_ statement from Line 7 is true, the _`stop()`_ method (on Line 8) closes the game window.

> ### Elif
>   
> The Elif keyword allows other conditions to be checked from the previous conditional statements. The Elif keyword will also allow entry into the code block beneath it and skip the rest of the Elif blocks below it.

On Line 9, _`elif key_down(event, " ") and (MY.grounded or MY.level_num > 3):`_ checks compound conditions. (A "compound condition" is when there are multiple conditions grouped together and nested in a single _`if`_ statement.) It checks if the spacebar has been pressed and if the player is on the ground (_`MY.grounded`_), or if the player is currently on stage 4 or higher (_`MY.level_num > 3`_). Note that we're using the term "stages" in this game, because we also use the term "level" to describe the chapters (which we call Levels) in the book, as well as the indentation level of your code.

On Line 10, _`MY.player.velocity.y = -700`_ makes Paul fall until the player presses the spacebar for Paul to fly upward.

On Line 11, the statement _`MY.grounded = False`_ sets the _`MY.grounded`_ variable to the Boolean _`False`_, which tells the program that Paul is no longer on the ground. This will affect the animations and Paul's velocity later on in the code.

On Line 12, we call the method _`jetpack_up_animation()`_ to animate Paul flying upward.

Line 13 contains the code comment, _`# Controls Paul's lefthand movement`_. This comment explains what Lines 14-18 do.

On Line 14, _`if key_held_down(pygame.K_LEFT):`_ checks if the left arrow key has been pressed.

The comment on Line 15, _`# Set Paul's velocity`_, explains what Line 16 does.

On Line 16, _`MY.player.velocity.x = max(MY.player.velocity.x - PLAYER_ACCEL, -PLAYER_MAX_SPEED)`_ sets Paul's velocity when he is moving to the left. We're setting the X velocity to the maximum of Paul's current velocity minus his acceleration, or to Paul's max speed. Basically, this sets a limitation so that Paul doesn't run too fast to the left.

On Line 18, _`MY.player.sprite = MY.paul_run_left`_ sets Paul's sprite to a new animation, which shows Paul running to the left.

On Line 19, the code comment, _`# Controls Pauls's righthand movement`_, describes Lines 20-24.

On Line 20, key presses are checked again. The statement _`elif key_held_down(pygame.K_RIGHT):`_ checks to see if it the player is holding down the right arrow button.

On Line 21, the code comment, _`# Set Paul's velocity`_, describes what Line 22 does.

On Line 22, the code _`MY.player.velocity.x = min(MY.player.velocity.x + PLAYER_ACCEL, PLAYER_MAX_SPEED)`_ sets Paul's velocity when he is moving to the right. This is similar to Line 16, where it limits how fast Paul moves, but this time it's for Paul moving to the right instead of to the left.

On Line 23, the comment, _`# Set Paul's righthand movement animation`_, describes Line 24.

On Line 24, _`MY.player.sprite = MY.paul_run_right`_ is almost exactly like Line 18, but this time we set Paul's sprite to the animation that shows Paul running to the right.

On Line 25, we have an _`else:`_ statement. The _`else:`_ block runs if no keys have been pressed.

On Line 26, we check if Paul is currently on the ground with the _`if MY.grounded:`_ statement. If Paul's on the ground, the program runs Lines 27-33.

On Line 27, the code comment, _`# Track and control velocity when grounded`_, describes Lines 28-33.

On Line 28, _`if MY.player.velocity.x > 0:`_ checks Paul's X-axis speed, to see if he's moving to the right. If so, then Lines 29-30 run, where it slows Paul down (Line 29) and then runs the right-facing idle animation (Line 30).

On Line 29, the variable `_MY.player.velocity.x`_ is Paul's speed when he is moving to the right. It is set to _`max(0, MY.player.velocity.x - PLAYER_DECEL)`_, which slows Paul down so that he stops moving.

On Line 30, _`MY.player.sprite = MY.paul_idle_right`_ sets Paul's sprite variable to show the right-facing idle animation.

Line 31 is just like Line 28, but with a _`<`_ symbol instead of a _`>`_ symbol. We check if Paul is moving to the left. Also, note that this is an _`elif`_ statement, which runs if Line 28 isn't true (which again means that Paul is moving to his leaft).

One Line 32, we set the velocity of Paul to be idle in a similar way as we did on Line 29, but with some key changes. The variable _`MY.player.velocity.x`_ is the same, but this time is set equal to _`min(0, MY.player.velocity.x + PLAYER_DECEL)`_ instead. The key differences between this line and Line 29 is _`min`_ rather than _`max`_ is used, and _`PLAYER_DECEL`_ is added rather than subtracted. 

This is to slow Paul down and stop him, when he's facing to the left.

On Line 33, we set Paul's _`MY.player.sprite`_ variable to the _`MY.paul_idle_left`_ variable, which switches Paul into the idle animation.

The comment on Line 34, _`# Track and control velocity when falling`_, describes Lines 35-39.

On Line 35, this _`else:`_ statement runs if Paul is falling and not yet on the ground.

On Line 36, _`if MY.player.velocity.x > 0:`_ checks if Paul is facing the right while he's falling.

On Line 37, which is almost identical to Line 29, we have this statement:

```python
MY.player.velocity.x = max(0, MY.player.velocity.x - PLAYER_AIR_DECEL)
```

The only difference between Lines 29 and 37 is that the _`PLAYER_AIR_DECEL`_ variable is used rather than _`PLAYER_DECEL`_ variable. That's because we're tracking and controlling the velocity of Paul falling while he's in the air!

On Line 38, _`elif MY.player.velocity.x < 0:`_ checks if Paul is facing to the left, like Line 31 does.

Line 39 is like Line 32, except it replaces the _`PLAYER_DECEL`_ variable with the _`PLAYER_AIR_DECEL`_ variable. Here is the Line 39 statement: 

```python
MY.player.velocity.x = min(0, MY.player.velocity.x + PLAYER_AIR_DECEL)
```

It controls Paul's velocity while he is falling and facing to the left.

On Line 41, the comment, _`# Track and control velocity when flying`_, describes Lines 42-46.

On Line 42, the _`if not MY.grounded:`_ statement runs if Paul is not on the ground. This is when he is jumping or flying.

On Line 43, _`if MY.player.velocity.x > 0:`_ is used to check if Paul is facing to the right, exactly like it is on Lines 28 and 36.

On Line 44, Paul's jetpack animation displays, where he is facing to the right. This animation is set with the code: _`MY.player.sprite = MY.paul_jetpack_right`_

On Line 45, _`elif MY.player.velocity.x < 0:`_ checks if Paul is facing to the left, like on Lines 31 and 38.

Line 46 displays the jet pack animation where Paul is facing to the left. The animation is set with this statement: _`MY.player.sprite = MY.paul_jetpack_left`_

The Line 48 comment, _`# Gravity`_, explains that Line 49 creates gravity for Paul.

On Line 49, the game's gravity is calculated and set using this statement: _`MY.player.velocity.y = min(MY.player.velocity.y + GRAVITY_ACCEL, PLAYER_TERMINAL_VEL)`_

The comment on Line 51, _`# Check for hazard collisions`_, explains Lines 52-60.

Line 52 is the first statement that starts the block of code that checks for a hazard collision. The code _`for hazard in MY.hazards:`_  runs a loop that checks through all the hazards in the stage to see whether Paul has run into one of them.

On Line 53, _`if MY.player.collides_with(hazard):`_ is the statement that checks if Paul has touched a hazard tile while he moves through the stage.

If Line 53 is true, then Line 54 reduces Paul's health by 1. This is done by the _`MY.player_health -= 1`_ statement.

Line 55 checks to see if Paul's health has reached zero with the _`if MY.player_health <= 0:`_ statement.

On Line 56, _`restart_level(MY.level_num)`_ restarts the game (from the first stage) if Paul's health has gone down to _`0`_.

On Line 57, the _`else:`_ block runs if Paul's health is greater than _`0`_, after he collides with a hazard tile.

On Line 58, to show that Paul is hurt after running into a hazard tile, this code displays his pain animation:

```python
MY.player.sprite = MY.paul_pain_right
```

On Line 59, _`MY.player.location = MY.player_start_position`_ moves Paul into his start position.

On Line 60, Paul's velocity is reset with the _`MY.player.set_velocity(0, 0)`_ statement. In other words, Paul stops moving!

**NEW CODE:** On Lines 63-66, you will write a _`for`_ loop that checks each battery. The block of code checks if Paul touches a floating battery (Line 64), removes that battery that he hits (Line 65), and then increases Paul's health (Line 66). For the instructions, see the next section, "Write Your Own Code."

The comment on Line 68, _`# Update Paul's location`_, describes Line 69.

On Line 69, _`MY.player.update(delta_time)`_ updates the movement and animations of Paul, which uses _`delta_time`_ as a parameter to keep all the updates in sync.

On Line 72, we set _`touching = False`_ before we check for wall collisions. Later on, if Paul does collide with a wall, this statement will be set to _`True`_.

On Line 73, _`for wall in MY.walls:`_ is a loop that checks each wall in the current stage.

On Line 74, _`if MY.player.collides_with(wall):`_ checks if a player hits a wall.

On Line 75, _`if MY.player.collision[DOWN]:`_ checks to see if Paul is moving downward when he collided with the wall. If he has, Lines 76-78 will run.

On Line 76, _`MY.player.snap_to_object_y(wall, DOWN)`_ shows Paul on top of the ground (which is considered a wall), without going through it.

On Line 77, _`MY.player.velocity.y = 0`_ sets Paul's vertical speed to _`0`_ to stop him from moving.

On Line 78, the statement _`MY.grounded = touching = True`_ sets Paul to be grounded (and not using his jetpack, which he uses later in the game).

On Line 79, _`if MY.player.collision[LEFT]:`_ checks if Paul has hit a wall on the left.

On Line 80, _`MY.player.snap_to_object_x(wall, LEFT)`_ puts Paul's sprite at the position in front of the left wall, which he hit. This prevents Paul from going past the wall.

On Line 81, _`MY.player.velocity.x = 0`_ sets Paul's speed to _`0`_, to stop him from moving through the wall.

On Line 82, _`touching = True`_ lets the game know that Paul has hit a wall.

On Line 83, _`if MY.player.collision[RIGHT]:`_ checks if Paul collides with a wall to his right.

Line 84 is similar to Line 80, but with a different parameter. It uses _`RIGHT`_ instead of _`LEFT`_. _`MY.player.snap_to_object_x(wall, RIGHT)`_ places Paul's sprite in front of the left wall, which he hit. This prevents Paul from going past the wall.

On Line 85, _`MY.player.velocity.x = 0`_ sets his horizontal movement speed to _`0`_ so that he does not move through the wall that he just collided with.

On Line 86, _`touching = True`_ captures the information that Paul has now touched a wall.

On Line 87, _`if MY.player.collision[UP]:`_ checks if Paul has hit a tile above him. This happens if Paul jumps and hits his head on the ceiling.

On Line 88, like with the other collisions, if Paul has hit a ceiling tile above him, then the function _`MY.player.snap_to_object_y(wall, UP)`_ is used to make sure Paul is positioned right below the ceiling tile and doesn't go through the ceiling.

On Line 89, _`MY.player.velocity.y = 0`_ makes sure Paul is no longer moving and doesn't go through the ceiling above him. Lines 88 and 89 work together to keep Paul from going through the ceiling.

On Line 90, like when Paul collides with any other wall, _`touching = True`_ tells the program that Paul has hit a tile, so that it can handle his movement and animations accordingly.

On Line 91, if the _`touching`_ variable is _`False`_ (Paul isn't touching a tile), then the program will run the _`if not touching:`_ code block.

On Line 92, _`MY.grounded = False`_ is set if Paul hasn't collided with anything. In other words, Paul is in the air and not touching the ground, a wall, or the ceiling.

On Line 94, the comment, _`# Check for exit portal collision`_, describes Lines 95-104.

On Line 95, _`if MY.player.collides_with(MY.exit_portal):`_ checks if Paul has collided with the exit portal, to move to the next stage or to win the game.

On Line 96, the _`if`_ statement _`if MY.level_num >= 1 and MY.level_num < 6:`_ checks if the current stage is between 1 and 5. If the stage is between 1-5, then Paul will move to the next stage. This is because stage 6 is the last stage in the game.

On Line 98, to move to the next stage, the variable _`MY.level_num`_ is increased by one by setting it to _`= MY.level_num + 1`_. For example, if Paul is on stage 2 and enters the portal, then he would start stage 3.

On Line 99, _`level_name_as_string = 'Level' + str(MY.level_num)`_ increases the stage name by one as well.

On Line 100, the variable _`tilemap`_ contains the layout of the stage and is loaded by using the _`read_file()`_ function. This function has the file location as its parameter to load and read a file. In this case, the parameter _`"Assets/" + level_name_as_string + ".txt"`_ is inside the function's parentheses.

On Line 101, the function _`load_level(tilemap)`_ takes the stage information stored in _`tilemap`_ and updates the game to show the new stage.

If Paul is currently on the last stage, stage 6, and he enters (collided with) the exit portal, then he has won the game! On Line 102, the statement _`elif MY.level_num == 6:`_ checks if the stage number is _`6`_.

On Line 104, the function _`change(2)`_ shows the Win screen.

On Line 107, the function _`update_level(delta_time)`_ updates all the animations and other information about the stage, according to the _`delta_time`_ variable. This keeps all the animations on the stage in sync.

On Line 110, _`Manager.register(Intro)`_ registers the introduction of the game. This file shows the introduction screen when you start the game.

On Line 111, _`Manager.register(sys.modules[__name__])`_ registers the name of the current file and stores that in the manager module. This file runs the main game.

On Line 112, _`Manager.register(Lose)`_ registers the game state when the player loses the game.

On Line 113, _`Manager.register(Win)`_ registers the game state when the player wins the game.

On Line 116, _`Manager.run(SCREEN, WINDOW, BLUE, "CHALLENGE2")`_ runs the game, with _`CHALLENGE2`_ set as one of the parameters, so that it knows which challenge of Level 5 you're building. This helps the **init.py** file know what code to run.

# Write Your Own Code

On Line 63, make sure you are indented at the same spot as the Line 62 comment. You want to create a for loop that checks each _`battery`_ object in your _`MY.batteries`_ list, so that you can see if Paul collides with it. (Batteries are what increase Paul's health points.) 
* To start, _**type in**_ the _`for`_ keyword.
* _**Add a space**_ and then _**type**_ _`battery`_ on the line, which is the variable that will be assigned to the object in the _`MY.batteries`_ list.
* _**Add a space**_ and type the word _`in`_ on the line. This keyword is used to check for the assigned objects within a list.
* _**Add a space**_ and _**type in**_ the _`MY.batteries`_ list. This list is like an array, and it holds each of the batteries' locations in variables that are saved in each spot or object within the list.
* _**Add a colon**_ to end the line, because it's a _`for`_ loop!

The final line of code is: _`for battery in MY.batteries:`_

On Line 64, you will write an _`if`_ statement that checks to see if the player has collided with the battery. Here's how to write this statement:
* Make sure Line 64 is indented to the right of Line 63.
* _**Type in**_ the _`if`_ keyword to build out an if statement. These kinds of statements ask if something is true or not, and if it is, the code under it runs!
* _**Add a space**_, and then _**type in**_ the _`MY.player.collides_with()`_ function.
* In the parentheses, _**type in**_ the _`battery`_ variable as the argument for the function. This takes the variable and checks whether the player collided with that specific battery.
* _**Add a colon**_ to end the line of code, because it's an _`if`_ statement.

Here's what that line of code is going to look like: _`if MY.player.collides_with(battery):`_

Line 65 runs if Paul touches a battery (which is what Line 64 checks for). Line 65 removes the battery from the _`MY.batteries`_ list, with the _`remove()`_ function. Complete this line of code:
* Make sure Line 65 is indented to the right of Line 64. It should be indented at the same level as Lines 54, 55, and 57.
* Type in the _`MY.batteries.remove()`_ function. This function removes the current battery from the list.
* In the parentheses, type in the _`battery`_ variable. 

On Line 66, you will write code to increase Paul's health by 1. Paul's health value is held in the _`MY.player_health`_ variable, and you add to his health by using the _`+=`_ operator and then typing the number _`1`_, since you are increasing his health by 1. Follow these instructions:
* _**Type in**_ the _`My.player_health`_ variable. Make sure your code on Line 66 is aligned with the code on Line 65.
* _**Add a space**_, and then _**type in**_ the _`+=`_ operator. That's a special operator that adds the number to the existing variable's number and then sets the variable to the new number. For example, if Paul had 5 health and touched a battery, then Paul's health would increase to 6. This line of code is the same as if your code was _`MY.player_health = MY.player_health + 1`_.
* _**Add another space**_, and then _**type in**_ the number _`1`_ at the end of the line. 

You're done! Run your code, and make sure it works!

# The Final Code

I included a solution file for Level 5: Creeper Chase Challenge 2. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Creeper Chase Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level5/CreeperChase_Challenge2_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the other challenge to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the other Challenges!

**[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1):** If you haven't taken this challenge yet, in this one, you're going to write code that will add a time limit for 45 seconds for each stage of the game.

**[Bonus Challenge](https://github.com/CodaKids/Python1/wiki/Level-5:-Bonus-Challenge):** In this extra challenge, you'll see how to make your own levels for Paul to run and jump (and fly) through! Practice your game design skills!

## More Level 5 Resources

* **[Level 5: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-5:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 5: Rewards](https://github.com/CodaKids/Python1/wiki/Level-5:-Rewards)** - If you completed the Creeper Chase program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

* **[Level 5: Creeper Chase: All Online Articles](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)** - Return back to the main Level 5 page, with all our online resources!

## Level 6

After you're completely done with Level 5 (did you do the challenges?), then it's time to move on to Level 6! While you read through Level 6 in your book, you can check out the resources from Paul Python, as he teaches you how to build the Boss Battle program:

* [Level 6: Boss Battle - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-6:-Boss-Battle:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase game!

-- Intelli-Scents