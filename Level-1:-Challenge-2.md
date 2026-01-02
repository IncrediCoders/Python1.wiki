![GitHubAvatar G_Look down 1](https://user-images.githubusercontent.com/127263132/229932252-992f6f6c-db81-4ef6-bf4d-7985e800741b.png)


_**Grafika Turtle** added this page on March 14, 2025_

<br/>

Let's begin your second challenge for level 1!

In this challenge, your goal is to go back and forth between Grafika's house and the school, a total of five times.

# Explaining the Code

On Line 2, _`from init import *`_ imports in the code from the **init.py** file. The code in that file grabs the files from your folder. In other levels, the import files will have more lines of code in them.

On Line 3, _`import turtle`_ brings in the _`turtle`_ module, which includes a lot of code you can use (called methods). For example, you can tell the turtle which direction to go in (and how far to go), you can set the color and shape of the turtle, etc. 

On Line 6, _`SCREEN = turtle.Screen()`_ creates a new window for your turtle program. In this case, _`SCREEN`_ is a variable that we are initializing. We put the function _`turtle.Screen()`_ into the variable _`SCREEN`_. Let's review what a variable is.

> ### Variable
>   
> A variable is a storage location (kind of like a drawer) that's given a specific name (such as _`SCREEN`_, in this example). A variable contains a known or unknown quantity of information, which is referred to as a value. For example, it could be a number or a string, which is a bunch of text in quotes (like, "Grafika is great at explaining things"). Or it could be other code, like another variable or a function (which is how we're using it).

Now let me explain what we mean when we say that we're initializing a variable.

> ### Initialize
>   
> To initialize means to set the value of a variable to something that starts the operation, in case we're constructing the loop. For example, in a loop we use a variable to track which pass of the loop we're on (such as the third time through). 

On Line 7, _`SCREEN.title("Mapster Spacebook")`_ sets the title name ("Mapster Spacebook") for the window that we created in the last line of code.

On Line 8, _`SCREEN.setup(1280, 800)`_ sets the size of the window that we made in the code from Line 6. 1280 x 800 represent the pixels that determine the size of the window.

On Line 9, _`SCREEN.bgpic(get_file("Assets/Background.gif"))`_ sets up our background image on the window. This image shows the map of the roads that you'll use, to move the turtle back and forth, from my house to the school (we'll be making five trips).

To review, here are Lines 6-9 again, which set up the window, the title of the window, set the size of the window, and put the background image in the window:

`SCREEN = turtle.Screen()`
`SCREEN.title("Mapster Spacebook")`
`SCREEN.setup(1280, 800)`
`SCREEN.bgpic(get_file("Assets/Background.gif"))`

# Moving the Turtle

On Line 12, _`turtle.shape("turtle")`_ creates a new turtle character using the code from the imported _`turtle`_ class.

On Line 13, _`turtle.color("green")`_ changes the color of the turtle character that you created in the code from Line 12. We change it to green using the code that we got from the imported _`turtle`_ class.

On Line 16, _`turtle.penup()`_ lifts the pen off the window so when it is moved, it does not create any lines on the window.

On Line 17, _`turtle.setx(460)`_ sets the x position of the turtle character that we created in the code from Line 12. The position is set to 460 pixels (to the right of the middle of the window).

On Line 18, _`turtle.sety(-275)`_ sets the y position of the turtle character that we created in the code from Line 12. The position is set to -275 pixels (below the middle of the window). Together, Lines 17 and 18 place the turtle at my turtle house!

On Line 19, _`turtle.pendown()`_ puts the pen back down on the window, so that when it is moved, it will create a straight line from its current location to its next location.

To review, here are Lines 12-19 that edit and move the sprite:

```python
turtle.shape("turtle")
turtle.color("green")
turtle.penup()
turtle.setx(460)
turtle.sety(-275)
turtle.pendown()
```

# Write Your Own Code

On Line 21, you'll see the code _`#The try block catches any exception if we end the game before the loop ends`_. The _`try`_ block goes from Lines 23-51.

On Line 22, you'll see the command _`try:`_ This is the first step in a _`try`_ and _`except`_ command combination that runs all the code in the _`try`_ block. Later, the _`except`_ command runs to provide an exception for when you can exit the _`try`_ block.  That will be on Lines 54-55. We leave the _`try`_ block when the user exits the program. This allows the program to close during the game loop (while the turtle is looping) without throwing an error (also called an exception message).

On Line 23, you'll see the code _`#TODO: Write a loop to go back and forth 5 times`_. You're going to add a loop that runs the same code five times. This line does not need to be uncommented because it is the instructions, not a part of the code. So, what's this loop I'm talking about?

> ### For Loop
>   
> A For loop is a group of code that will repeat as many times as possible as long as the condition is true. For example, let's say your condition is that the loop will run until your variable equals 10. If your variable is initially set to equal zero, and you add one to your variable each time the loop runs, then your loop runs 10 times. This saves you from writing those lines of code more than one time.

On Line 24, you'll see _`#To learn more about loops, follow the instructions on the wiki page`_. You're here! To learn more about Python For Loops, see these online articles:
* [Python For Loops - W3 Schools](https://www.w3schools.com/python/python_for_loops.asp)
* [Python For Loops - Geeks for Geeks](https://www.geeksforgeeks.org/python-for-loops/)
* [For loops in Python documentation](https://wiki.python.org/moin/ForLoop)

On Line 25, you're writing your first line of code! Since you are making a loop, you want to set the conditional statement first. Let me describe what a conditional statement is:

> ### Conditional Statement
>   
> Conditional statements check to see if your condition is true. For example, _`for jellybean in range(5)`_ assigns the number 0 to the _`jellybean`_ variable the first time, and then it adds 1 to the variable each time the loop runs. (We call this an increment.) You exit the loop when _`jellybean`_ equals 5.

Inside of each conditional statement, there has to be a condition that can be either true or false (such as whether _`jellybean`_ is equal to 5). Next, I'll explain what a condition is.

> ### Condition
>   
> A condition is a statement that is created by the programmer, which evaluates whether an action is true or false. For example, when we run an _`if`_ condition, we might check _`if tacos > 5:`_

You'll want to start your conditional statement (on Line 25), by typing the word _`for`_ first. This is a _`for`_ loop. _**Type _`for`_ onto the line and then add a space**_. (Be sure to stay on the same line of code. You should be at the same indentation levels as Lines 23-24.)

Next, you'll want to create a new variable, like I described earlier. It is helpful to name a variable based on its purpose. In this case, _**type in**_ _`trip_number`_ as your variable name. 

Then _**add a space and type**_ _`in range (5):`_

The number _`5`_ is for how many times you're running your loop. In this case, the turtle is going back and forth, to and from school, five times. Make sure you end your _`for`_ loop statement with a colon!

Next, let me describe what the _`in`_ and _`range`_ functions mean, so you can use it for this challenge:

> ### In Range
>   
> A variable that you create, such as the "trip_number" variable, assumes that you start at 0 and are incrementing by one. This is because there is only one argument. Then, each time the loop runs, your variable will increase by one (it increments). In this case, you want to make _`5`_ trips, so the way we write this in Python is _`in range(5)`_.

Again, make sure you end the line with a colon. When you put all of these together, you'll have written _`for trip_number in range(5):`_ on Line 25.

Line 26 says, _`#TODO: In your loop, write the code to go to the school and then to get back`_, and Line 27 says, _`# (You can use your code you wrote from the instructions in the book!)`_. That's true. The instructions for Lines 28-36 are in the book, on Pages 9-10. However, the Line numbers are different.

Next, you're going to write the code for Lines 28-36. This code will take the turtle from Grafika's Turtle House (on the lower right corner of the background map) to IncrediCoders Academy, in the upper left corner of the map. As the comment says, you can use the instructions and code from the book to fill in this section.

For the code on lines 28-47, there are three important things to remember:

1. Make sure you're properly indented, before writing your code.
2. There are two commands for each movement: one to turn the turtle and one to move it forward.
3. We'll leave blank lines on Lines 32, 37, and 43. This helps make it easier to understand what the code is doing.

On Line 28, start the first movement by giving your first command to the turtle. Looking at the map, you see that the turtle needs to turn left 180 degrees, to face to your left. As a result, _**type**_ _`turtle.left(180)`_ on Line 28.

On Line 29, continue the first movement by giving the second command to the turtle. Looking at the map to get to the next turn in the road, the turtle needs to move forward 510 pixels. _**Type**_ _`turtle.forward(510)`_  on Line 29.

On Line 30, you will turn the turtle again. When you look at the map, you'll see that the turtle character needs to turn _`90`_ degrees to the right. _**Type**_ _`turtle.right(90)`_ on Line 30.

On Line 31, you'll move the turtle forward _`220`_ pixels to the next turn in the road. _**Copy your code from Line 29**_, but _**change the distance**_ to _`220`_ pixels instead.

You'll leave Line 32 blank.

On Line 33, you'll turn the turtle to the left _`90`_ degrees. _**Copy your code from Line 28**_, but _**change the degrees**_ to _`90`_ instead.

On Line 34, you'll move the turtle forward _`490`_ pixels. _**Copy your code from Line 31**_, but _**change the distance**_ to _`490`_ pixels instead.

On Line 35, you're going to point the turtle so that it's heading towards the school. You'll turn it to the right _`90`_ degrees. _**Copy your code from Line 30**_. That's it! That code also turns the turtle _`90`_ degrees!

And then on Line 36, now that the turtle is facing the direction of the school, _**type the code that moves the turtle forward `250` pixels**_. If you get stuck, see what you did on Line 34.

Leave Line 37 blank, so that it's easier to understand what the code is doing. You've completed the turtle's trip to the school!

Since you have reached the school, the comment on Line 38 lets you know that now you need to write the code to go back to Syntax's and my Turtle House in the lower-right corner of the map.

Next, you'll start the code for the turtle's journey from the school back to the Turtle House. This movement will have eight commands before reaching the Turtle House, which you'll write on Lines 39-47, with a blank space on Line 43. 

On Line 39, _**write the command to turn the turtle `180` degrees to the left**_. This turns the turtle around, so that it's facing down on the map. If you get stuck, see what you wrote on Line 33. You should be indented at the same level as the comment on Line 38.

On Line 40, _**move the turtle forward 250 pixels**_, as it leaves the school. This is the exact same line of code as Line 36, when the turtle traveled up this distance.

On Line 41, _**turn the turtle to the left 90 degrees**_. 

On Line 42, _**move the turtle forward 490 pixels**_. 

Leave Line 43 blank.

On Line 44, _**turn the turtle to the right 90 degrees**_. Again, you'll want to make sure you're indented at the same level as Lines 26-42.

On Line 45, _**move the turtle forward 220 pixels**_. 

On Line 46, _**turn the turtle to the left 90 degrees**_, to face my Turtle House! You're almost there!

On Line 47, _**move the turtle forward 510 pixels**_ so it can get back to the Turtle House! You made it back! That's the last line of code that you're going to write in this challenge!

On Line 48, you'll see the comment _`# End the loop here`_. The loop has ended, and you're finished writing the code for this challenge! You should see Lines 26-47 all indented to the right one level to the right of the _`for`_ loop on Line 25. Since Lines 28-47 take the turtle to the school and back, all those lines of code repeat five times in the loop! 

I left Line 49 blank to visually separate the loop from the last few lines of code. 

The comment on Line 50 states, _`#This line stops the window from closing once we make it to the end`_. It explains that the function below the comment makes sure the window doesn't close. That code is _`turtle.done()`_ on Line 51.

Next, you'll see the code comment on Line 53, _`# If the game ends early before the loop finishes, we print to the console`_. This comment explains the _`except`_ command that we mentioned earlier. It helps make sure the user can exit the program, during the loop, without creating an error message.

Line 54 runs the _`except:`_ command. Line 55 is in the _`except`_ block and prints to the console to avoid the error message. The code _`print("Ended early")`_ is indented to the right of Line 54. That's our last line of code in the file!

Run the code and see if it works. If you are running into issues, make sure that Lines 28-47 are all tabbed (indented to the right of Line 25)! 

Congratulations! You have made it to the house and back five times! And, thankfully, my house didn't move! Afterall, it is on the back of a giant turtle!

# Next Steps

## More Level 1 Resources

In addition to this page, we also have Level 1 Help (for the main game, in the book), the Level 1 Challenge 1 instructions, Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 1: Help](https://github.com/CodaKids/Python1/wiki/Level-1:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 1: Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-1:-Challenge-1)** - On this page, I show you how to map a different route to our school, the IncrediCoders Academy. This time, we're going to cross the bridge, over the lake.

* **[Level 1: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-1:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Turtle Graphics. 

* **[Level 1: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-1:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 1: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-1:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the Turtle, and one person is the Programmer!

* **[Level 1: Rewards](https://github.com/CodaKids/Python1/wiki/Level-1:-Rewards)** - If you completed the Turtle Map project that we talked about in the car, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Turtle Award digital download, to show off your accomplishment!

## Level 2

After you're completely done with Level 1 (did you do the Challenge 1?), then it's time to move on to Level 2! While you read through Level 2 in your book, you can check out the resources from Mrs. Scratcher, as she teaches you how to build the Class Discussion program shown here:

* [Level 2: Class Introductions: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-2:-Class-Introductions:-All-Online-Resources)
