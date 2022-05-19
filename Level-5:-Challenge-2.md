Let's begin your second challenge for Level 5!

You are going to write code that will add batteries to the game. Paul collects the batteries to regain his health!

To find the Level 5 Challenge 2 code template, open the **Level 5** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [CreeperChase_Challenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level5/Challenges/Challenge2/CreeperChase_Challenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:

* [Explaining the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#explaining-the-code)
* [Write Your Own Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#write-your-own-code)
* [Copy the Code](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2#copy-the-code)

On Line 2, `from init import *`, initializes the program (init). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 5, `def update(delta_time)` updates each time a key is pressed or a button is clicked (these are called an events). This method will continuously check for these events while the game is running.

On Line 6, `for event in pygame.event.get():` starts a for loop that runs for every event in the pygame file.

On Line 7, there is the statement `if event.type == pygame.QUIT:` which checks if the player has clicked to close the game window. 

On Line 8, if the if statement above is true, the `stop()` method closes the game window.

On Line 9, `elif key_down(event, " ") and (MY.grounded or MY.level_num > 3):` checks three conditions. It checks if the spacebar has been pressed and if the player is on the  ground (`MY.grounded`) or if the current level is 4 or higher (`MY.level_num > 3`). 

On Line 10, `MY.player.velocity.y = -700` which allows Paul to use his jetpack to jump.

On Line 11, the boolean `MY.grounded = False` so that the program knows that Paul is no longer on the ground. This will effect the animations and Paul's velocity later on in the code.

On Line 12, the method `jetpack_up_animation()` animates Paul's jetpack moving upward.

On Line 14, `if key_held_down(pygame.K_LEFT):` checks if the left arrow key has been pressed.

On Line 16, the code `MY.player.velocity.x = max(MY.player.velocity.x - PLAYER_ACCEL, -PLAYER_MAX_SPEED)` sets Paul's velocity when he is moving to the left.

On Line 18, `MY.player.sprite = MY.paul_run_left` sets Paul's sprite to the running to the left animation.

On Line 20, key presses are check again, this time to see if it is the right arrow. The statment `elif key_held_down(pygame.K_RIGHT):` does this.

On Line 22, the code `MY.player.velocity.x = max(MY.player.velocity.x - PLAYER_ACCEL, -PLAYER_MAX_SPEED)` sets Paul's velocity when he is moving to the right.

On Line 24, `MY.player.sprite = MY.paul_run_right` is almost exactly like line 21, this time setting Paul's sprite to the running to the right animation.

On Line 25, we have an `else:` statement, which is entered if no keys have been pressed.

On Line 26, we check if Paul is currently on the ground with the `if MY.grounded:` statement.

On Line 28, `if MY.player.velocity.x > 0:` checks if Paul is idle and facing the right while on the ground.

On Line 29, the variable `MY.player.velocity.x` is Paul's speed when he is moving to the right, it is set to `max(0, MY.player.velocity.x - PLAYER_DECEL)` which means he is not moving at all.

On Line 30, Paul's sprite is set to the right facing idle animation by making `MY.player.sprite = MY.paul_idle_right`.

On Line 31, which is just like line 31 but with a `<` rather than a `>`, we check if Paul is idle and facing the left.

One Line 32, we set the velocity of Paul to be idle in a similar way as we did on line 29 but with some key changes. The variable `MY.player.velocity.x` is the same, but this time is set equal to `min(0, MY.player.velocity.x + PLAYER_DECEL)` instead. The key differences between this line and 29 is min rather than max is us, and `PLAYER_DECEL` is added rather that subtracted.

On Line 33, Paul's sprite, `MY.player.sprite`, is set facing the left and idle by equaling it to `MY.paul_idle_left`.
