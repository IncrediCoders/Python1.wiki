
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

On Line 2, _`from init import *`_ initializes the program (by importing the code from the **init.py** file). This includes code that imports other modules. It sets variables for colors, directions, and the time limit. It creates classes and functions for pressing and holding the keyboard keys, drawing shapes on the screen, getting the image files from the Assets folder, and a lot more! It also sets up the window and game screen for the Creeper Chase game. It loads the stages and tile images. This _`import`_ statement allows you to use all the **`init.py`** code in your **CreeperChase_Challenge1.py** file, for the rest of your program.

**NEW CODE:** On Line 5, you are going to write your own code to set the timer for 45 seconds. See the next section, "Write Your Own Code", for guidance. 

On Line 10, _`def update(delta_time):`_ updates each time a key is pressed or a button is clicked (these are called _events_). This function will continuously check for these events while the game is running. 

> ### Event
>   
> An event in Pygame is action performed by the user to interact with the game. An event can be captured and categorized so that we can associate an action with the event.

In Python, the keyword _`def`_ creates (or defines) a named function object, stores it in memory, defines the function's parameters, defines the function's body (the code that runs when you call it), and allows you to reuse the code anywhere in your program.

> ### Function
>   
> A function is a reusable block of code written to perform a task.

On Line 11, _`for event in pygame.event.get():`_ starts a _`for`_ loop that runs for every event in the Pygame file.

On Line 12, the statement `if event.type == pygame.QUIT:` checks if the player has clicked the X in the corner (on Windows) to close the game window. 

On Line 13, if the _`if`_ statement above it is true (if the player clicks the exit button on the window), then the _`stop()`_ function closes the game window.

On Line 14, _`elif key_down(event, " ") and (MY.grounded or MY.level_num > 3):`_ checks three conditions. It checks if the spacebar has been pressed and if the player is on the ground (_`MY.grounded`_) or if the current level (which we're calling a _stage_) is 4 or higher (_`MY.level_num > 3`_). Basically, this checks if Paul has jumped or has flown (in stages 4-6).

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

> ### Variable
>   
> A variable is a named container for storing data values.

On Line 35, _`MY.player.sprite = MY.paul_idle_right`_ sets Paul's sprite to the right-facing idle animation.

On Line 36, which is similar to Line 33 but with a _`<`_ rather than a _`>`_, we check if Paul is idle and facing the left: _`elif MY.player.velocity.x < 0:`_

One Line 37, we set the velocity of Paul to be idle in a similar way as we did on Line 34, but with some key changes. The variable _`MY.player.velocity.x`_ is the same, but this time it's set equal to _`min(0, MY.player.velocity.x + PLAYER_DECEL)`_ instead. The key differences between this line and Line 34 is _`min`_ rather than _`max`_ is used, and _`PLAYER_DECEL`_ is added rather that subtracted. These changes are for stopping Paul as he moves to the left (rather than to the right, like on Line 34).

On Line 38, Paul's _`MY.player.sprite`_ variable is set to face the left and include an idle animation. The variable is set to be equal to the value of the _`MY.paul_idle_left`_ variable.

On Line 40, this _`else:`_ statement means that Paul is falling and not yet on the ground.

On Line 41, _`if MY.player.velocity.x > 0:`_ checks if Paul is facing the right, like Line 33 does.

On Line 42, the code _`MY.player.velocity.x = max(0, MY.player.velocity.x - PLAYER_AIR_DECEL)`_ is similar to Line 34. The only difference between the two lines is that the `PLAYER_AIR_DECEL` variable is used as the argument instead of `PLAYER_DECEL` on Line 34. As Paul falls through the air, he slows down at a slower rate than if he were touching the ground. This way the player can move Paul still while he's falling.

On Line 43, _`if MY.player.velocity.x < 0:`_ checks if Paul is facing the left, like Line 36 does.

Line 44 is like Line 37, except it replaces the `PLAYER_DECEL` argument with _`PLAYER_AIR_DECEL`_ instead. The final statement is _`MY.player.velocity.x = min(0, MY.player.velocity.x + PLAYER_AIR_DECEL)`_ on Line 44.

On Line 46, the code comment, _`# Track and control velocity when flying`_, explains Lines 47-51.

On Line 47, _`if not MY.grounded:`_ runs Lines 48-51, if Paul is not on the ground (this is when he is jumping or flying).

On Line 48, _`if MY.player.velocity.x > 0:`_ is used to check if Paul is facing right, exactly like it is on Lines 33 and 41.

On Line 49, we display Paul's jetpack animation, where he is facing the right. _`MY.player.sprite = MY.paul_jetpack_right`_ sets the new animation.

On Line 50, _`elif MY.player.velocity.x < 0:`_ checks if Paul is facing the left, like Lines 36 and 43 do.

On Line 51, _`MY.player.sprite = MY.paul_jetpack_left`_ sets the sprite animation for Paul's left-hand jetpack movement.

On Line 53, the code comment, _`# Gravity`_, implies that Line 54 sets the gravity for Paul.

On Line 54, _`MY.player.velocity.y = min(MY.player.velocity.y + GRAVITY_ACCEL, PLAYER_TERMINAL_VEL)`_ calculates and sets the game's gravity. 

On Line 57, _`for hazard in MY.hazards:`_ is the first line that starts the _`for_` block of code, which checks for a hazard collision. It loops through all hazards in the stage to see whether Paul has run into one of them.

Line 58 contains the code comment, _`# Check if the player has touched a hazard`_. That explains what the _`if`_ statement on Line 59 does.

On Line 59, `if MY.player.collides_with(hazard):` checks if Paul has touched a hazard tile while moving through the stage. If so, the program runs Lines 60-65.

Line 60 contains the code comment, _`# Show the animation for Paul getting injured`_, which explains Line 61.

On Line 61, _`MY.player.sprite = MY.paul_pain_right`_ displays the sprite animation that flashes, showing that Paul is hurt after he runs into the hazard tile. This is Paul's pain animation.

On Line 62, you'll see the code comment, _`# Reset the location to the starting point`_, which explains Line 63.

On Line 63, `MY.player.location = MY.player_start_position` moves Paul back to the entrance portal of the current stage for the player to try the stage again.

On Line 64, you'll see the code comment, _`# Set the speed to 0 in both directions`_, which explains Line 65.

On Line 65, `MY.player.set_velocity(0, 0)` resets Paul's velocity back to zero. So even if Paul is moving when he touches the hazard tile, then we stop him. When Paul reappears back at the beginning of the stage he drops down and is no longer moving in either direction. 

The comment on Line 67, _`# Update Paul's location`_, explains Line 68.

On Line 68, _`MY.player.update(delta_time)`_ updates the movement and animations of Paul. The variable _`delta_time`_ is used as the parameter to keep all the updates in sync.

You should see the code comment on Line 70: _`# Check for wall collisions`_. This comment explains that Lines 71-91 are going to check each wall to see if Paul's sprite collides with it.

Line 71 sets the _`touching`_ variable equal to the _`False`_ Boolean. We set _`touching = False`_ before we check for wall collisions. Later on, if Paul does collide with a wall, the _`touching`_ variable will be set to the _`True`_ Boolean instead.

> ### Boolean
>   
> In programming, a Boolean is a data type that can only hold one of two possible values: _`True`_ or _`False`_. It's a yes/no or on/off switch (also called a condition). Programs use Booleans to make decisions and control the flow of the code. We use the Boolean to say whether or not Paul is colliding with a wall. Other examples might be whether a user is logged into an application, whether a number is greater than 10, or if a player won a game.

On Line 72, the loop _`for wall in MY.walls:`_ checks each wall in the current stage.

On Line 73, if a player collides with any wall, it is caught by the statement, _`if MY.player.collides_with(wall):`_

On Line 74, _`if MY.player.collision[DOWN]:`_ checks to see if Paul is moving downward when he collided with the wall. If he has, Lines 75-77 will run.

On Line 75, _`MY.player.snap_to_object_y(wall, DOWN)`_ is used to make Paul land on the floor.

On Line 76, _`MY.player.velocity.y = 0`_ sets Paul's vertical speed to _`0`_ to stop him from falling further.

On Line 77, _`MY.grounded = touching = True`_ sets both variables to the _`True`_ Boolean, since Paul is now on the ground and touching a tile.

On Line 78, _`if MY.player.collision[LEFT]:`_ checks if Paul has hit a wall on the left.

On Line 79, _`MY.player.snap_to_object_x(wall, LEFT)`_ places Paul's sprite up against the wall he hit.

On Line 80, _`MY.player.velocity.x = 0`_ sets Paul's speed to _`0`_, while he is moving horizontally. This stops him from moving through the wall.

On Line 81, `touching = True` updates the _`touching`_ variable so that the game knows Paul has hit a wall.

On Line 82, if _`MY.player.collision[RIGHT]:`_ checks if Paul has collided with a wall to our right.

On Line 83, _`MY.player.snap_to_object_x(wall, RIGHT)`_ is just like Line 79, but with a different parameter. We use the _`RIGHT`_ variable as our parameter instead of the _`LEFT`_ variable. This function snaps Paul's sprite up against the wall when he runs into it.

On Line 84, _`MY.player.velocity.x = 0`_ sets Paul's horizontal movement speed to _`0`_ so that he does not move through the wall that he just collided with.

On Line 85, since Paul has now touched a wall, _`touching = True`_ updates the _`touching`_ variable so that the game knows Paul has hit a wall.

On Line 86, _`if MY.player.collision[UP]:`_ checks if Paul has hit a tile above him. If so, our program runs Lines 87-89.

On Line 87, like with the other collisions, if Paul has hit the wall above him, the function _`MY.player.snap_to_object_y(wall, UP)`_ is used to snap Paul's sprite into its proper place against the ceiling.

On Line 88, _`MY.player.velocity.y = 0`_ makes sure Paul is no longer moving and doesn't go through the wall above him.

On Line 89, like when Paul collides with any other wall, _`touching = True`_ lets the program know that Paul is touching a wall.

On Line 90, _`if not touching:`_ checks if the _`touching`_ variable is set to the _`False`_ Boolean. If so, the program runs Line 91.

On Line 91, `MY.grounded = False` is set if he has not collided with anything, meaning he is in the air and not touching the ground.

**NEW CODE:** On Line 94, you will write code to make the timer count down. See the next section, "Write Your Own Code," for some guidance.

**NEW CODE:** On Lines 97-98, you will write code that checks if the timer has reached _`0`_ and has run out. If so, you will display the Lose screen. See the next section, "Write Your Own Code," for some guidance.

Line 100 shows the comment, _`# Check for exit portal collision`_. Lines 101-120 make up an _`if`_ block that checks if Paul touches the exit portal. If so, then it updates several aspects of the game.

On Line 101, _`if MY.player.collides_with(MY.exit_portal):`_ checks if Paul has collided with the exit portal to move to the next stage, or to win the game.

On Line 102, the _`if`_ statement _`if MY.level_num <= 2:`_ checks if the current stage is 1 or 2. If the stage is 1 or 2, then Paul will move to the next stage, as another stage where Paul runs and jumps. It's basically checking to see if Paul completed the stage and if it's before stage 4. Once you get to stage 4, the game changes to a flying game instead. That gets checked by the _`elif`_ statement on Line 110.

If Line 102 is true (you just completed stage 1 or 2), then Lines 103-109 run. Several of those lines are comments.

On Line 103, you'll see the comment, _`# Load and run the next level`_. Lines 104-107 load the next stage, for stages 2 and 3.

On Line 104, _`MY.level_num = MY.level_num + 1`_ increases the variable _`MY.level_num`_ by one. It increments the value of the variable, adding one to the variable each time the _`if`_ statement (on Line 102) runs.

On Line 105, _`level_name_as_string = 'Level' + str(MY.level_num)`_ updates the number of the stage name as well, by writing .

On Line 106, the variable `tilemap` is the layout of the stage and is loaded by using the `read_file()` function. This function has the file location as its parameter to load and read a file. In this case the parameter is _`"Assets/" + level_name_as_string + ".txt"`_.

On Line 107, the function _`load_level(tilemap)`_ takes the stage information stored in the _`tilemap`_ variable, passes it as a parameter into the function, and updates the game to show this new stage.

Line 108 shows the comment, _`# Reset timer`_, to tell you what Line 109 does. Developers use comments like this a lot so that other coders know what their code does.

**NEW CODE:** On Line 109, you will write code that resets the timer to be at _`45`_ seconds again. See the next section, "Write Your Own Code," for some guidance.

On Line 110, _`elif MY.level_num >= 3 and MY.level_num < 6:`_ checks if the stage you're entering into is greater than _`3`_ and less than _`6`_, which means you'd be about to start stage 4 or 5. Also, keep in mind that this whole _`if`_ block (Lines 101-120) only runs if Paul touches an exit portal at the end of a stage.

On Line 111, you'll see the code comment, _`# Load and run the next stage`_. Lines 112-115 are going to do that.

On Line 112, _`MY.level_num = MY.level_num + 1`_ increments the stage number by one. This is the exact same line of code as Line 104. For example, if you just finished stage 5, then it increments the stage number up to stage 6. It uses this variable in the string name in Line 113 and then the file name on Line 114, in order to load the next stage into the game screen.

On Line 113, _`level_name_as_string = 'Level' + str(MY.level_num)`_ uses the _`MY.level_num`_ variable that you just updated (to the next stage), and then it passes that variable as a parameter into the str() function. That function turns the stage number value into a string so that it can concatenate the 'Level' string in with the stage number. That creates the filename that you're going to assign to a variable in Line 114.

> ### Concatenate
>   
> In programming, concatenation is not a cat mutation serum (nice try though). It's when you essentially glue two strings together to make a new string. 

On Line 113, we took the _`'Level'`_ string value and concatenated the number as a string. We glued them together. So, if you were on stage 5 and moved to stage 6 (in Line 112), then Line 113 passes the number 6 through the _`str()`_ function to make it a string. The _`+`_ operator does the concatenation. And then we set that new string (_`Level6`_) into the _`level_name_as_string`_ variable. We use that variable on Line 114.

On Line 114, _`tilemap = read_file("Assets/" + level_name_as_string + ".txt")`_ concatenates the file path as your parameter (for example, it might become **Assets/Level6.txt**) and passes it into the _`read_file()`_ function. In other words, you're setting the path for the next stage file into the _`tilemap`_ variable. This is the exact same line of code as Line 106.

On Line 115, _`load_level(tilemap)`_ passes the file path into the _`load_level()`_ function to get the next stage ready to go! This is the same line of code as Line 107.

Line 116 shows the comment, _`# Reset the timer`_. That's what you're going to write on Line 117.

**NEW CODE:** On Line 117, you will write code that resets the timer to be at 23 seconds. See the next section, "Write Your Own Code," for some guidance.

On Line 118, _`elif MY.level_num == 6:`_ runs only if Paul is currently on the last stage, number 6, and has collided with the exit portal. If that's the case, then he has won the game! 

Line 119 displays the code comment, _`# Show the Win screen`_. This is what Line 120 does.

On Line 120, shows the Win screen with the same function you used before on Line 98 to show the Lose screen. This time the parameter is _`3`_, making the function _`change(3)`_ instead. 

Line 122 shows the comment, _`# Update the stage assets`_. That's what Line 123 does.

On Line 123, the function _`update_level(delta_time)`_ updates all the animations and other information about the stage according to the _`delta_time`_ variable, which keeps all the animations on the stage in sync.

Line 125 includes the comment, _`# Register the states`_. Lines 126-129 register the different states, which act like modes of the game.

On Line 126, _`Manager.register(Intro)`_ registers the starting screen. 

On Line 127, _`Manager.register(sys.modules[__name__])`_ registers the name of the current file and stores that in the manager module. This file runs the main game.

On Line 128, _`Manager.register(Lose)`_ registers the game state when the player loses the game. This is the screen that says, "You Lose!" The player sees this screen if the time runs out on any stage. They then have to start the game over on stage 1 again.

On Line 129, _`Manager.register(Win)`_ registers the game state when the player wins the game. This is the screen that says, "You Win!" The player sees this screen if they complete stage 6 without having run out of time on any of the stages.

The comment on Line 131 says, _`# Run the game`_. The code on Line 132 runs your game!

On Line 132, `Manager.run(SCREEN, WINDOW, BLUE, "CHALLENGE1")` runs the game, with "CHALLENGE1" as one of the parameters so that it knows which Level 5 challenge to run.

# Write Your Own Code

On Line 5, you are going to make the timer last 45 seconds. 
* _**Write in**_ _`MY.timer`_ as the timer variable. 
* _**Add a space**_, and then _**type in**_ the equal (_`=`_) operator. **Add another space**.
* _**Write**_ _`45`_ to set the timer to 45 seconds. When you start the first stage, you have 45 seconds to complete the stage.

On Line 6, you're going to check if the stage is 4 or more:
* _**Type in**_ _`if`_ to begin this _`if`_ statement.
* _**Add a space**_ and then _**type in**_ the _`MY.level_num`_ variable. 
* _**Add another space**_ and then _**type in**_ the _`>=`_ (greater than or equal to) operator.
* _**Add another space**_ and then _**type in**_ _`4`_ as our value.
* _**Add a colon**_ at the end of the line. There should be no spaces between the _`4`_ and the _`:`_ symbol.

You do this in order to change the timer to 23 seconds, starting on stage 4. This is to add a little more of a challenge to the game.

On Line 7, make sure you're indented to the right of Line 6. This line runs if Line 6 is true (if you're on stage 4 or higher). Here's what you'll write:
* _**Type in**_ the _`MY.timer`_ variable.
* _**Add a space**_, _**type in**_ the _`=`_ operator, and then _**add another space**_.
* _**Type in**_ the number _`23`_ at the end of this line.

Line 7 reduces your timer down to give you more of a challenge in the second half of the game.

On Line 94, you are going to write code that makes the timer count down. 
* _**Type in**_ the _`MY.timer`_ variable.
* _**Add a space**_, and then _**type in**_ the _`-=`_ operator. This operator is going to subtract _`delta_time`_ from the timer variable and then save the results back into the _``MY.timer``_ variable. 
* _**Add another space**_, and then _**type in**_ the _`delta_time`_ variable. 

On Line 97, you will write an _`if`_ statement that checks if the timer has reached _0_:
* _**Type in**_ _`if`_ to start the line. You should be at the same indentation level as Line 96. 
* Next, _**add a space**_, and then _**type in**_ the _`MY.timer`_ variable.
* _**Add another space**_ and then _**type in**_ the less-than-or-equal-to (_`<=`_) operator. 
* _**Add another space**_ and _**type in**_ the number zero (_`0`_). 
* _**Add a colon**_ at the end of the line, after the _`0`_. This is part of the Python syntax, to add a colon at the end of all _`if`_, _`elif`_, _`for`_, and _`while`_ statements. It signifies that there should be a block of code indented under (and to the right of) the statement.

On Line 98, you will write the same function that is on Line 120. Line 120 shows the Win screen, but here we will show the Lose screen instead. On Line 98:
* _**Type in**_ the _`change()`_ function. 
* In the parentheses, _**type in**_ the number _`2`_ as your parameter. 

On Line 109, you will write code that sets the timer to 45 seconds. Look back at Line 5 where you set the _`MY.timer`_ variable equal to _`45`_. Make sure your code is indented at the same level as Lines 103-108, and then _**write the same code**_ as Line 5 on this line (Line 109). 

You can either delete the code comment that's on Line 109 or write the code to the left of the code comment. Any code to the left of a comment will still run. Any comments to the right of the code should explain the line of code. 

On Line 117, you will write code that sets the timer to 23 seconds. _**Write the same line of code**_ as you did on Line 109. This time, _**change the value**_ (to the right of the equal sign) to _`23`_ instead. This makes the last three stages more difficult by giving you less time to complete them.

Just like on Line 109, you'll either need to replace the code comment or make sure the code is to the left of the code comment (so that it runs).

# The Final Code

I included a solution file for Level 5: Creeper Chase Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, it doesn't compile/run, or something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Creeper Chase Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level5/CreeperChase_Challenge1_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the other challenge to chase the Creeper and learn more! When you're done, you can move on to Level 6, the Boss Battle!

## Take the other Challenges!

**[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2):** In this challenge, you are going to add batteries to the game. Paul collects the batteries to regain his health.

**[Bonus Challenge](https://github.com/CodaKids/Python1/wiki/Level-5:-Bonus-Challenge):** In this extra challenge, you'll see how to make your own stages for Paul to run and jump (and fly) through! Practice your game design skills!

## More Level 5 Resources

* **[Level 5: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-5:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 5: Rewards](https://github.com/CodaKids/Python1/wiki/Level-5:-Rewards)** - If you completed the Creeper Chase program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

* **[Level 5: Creeper Chase: All Online Articles](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)** - Return back to the main Level 5 page, with all our online resources!

## Level 6

After you're completely done with Level 5 (did you do the challenges?), then it's time to move on to Level 6! While you read through Level 6 in your book, you can check out the resources from Paul Python, as he teaches you how to build the Boss Battle program:

* [Level 6: Boss Battle - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-6:-Boss-Battle:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase!

-- 