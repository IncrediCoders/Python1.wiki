![GitHubAvatar G_Look down 1](https://user-images.githubusercontent.com/127263132/229932252-992f6f6c-db81-4ef6-bf4d-7985e800741b.png)


_**Grafika Turtle** added this page on March 14, 2023_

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

> `SCREEN = turtle.Screen()`

> `SCREEN.title("Mapster Spacebook")`

> `SCREEN.setup(1280, 800)`

> `SCREEN.bgpic(get_file("Assets/Background.gif"))`

# Moving the Turtle

On Line 12, _`turtle.shape("turtle")`_ creates a new turtle character using the code from the imported _`turtle`_ class.

On Line 13, _`turtle.color("green")`_ changes the color of the turtle character that you created in the code from Line 12. We change it to green using the code that we got from the imported _`turtle`_ class.

On Line 16, _`turtle.penup()`_ lifts the pen off the window so when it is moved, it does not create any lines on the window.

On Line 17, _`turtle.setx(460)`_ sets the x position of the turtle character that we created in the code from Line 12. The position is set to 460 pixels (to the right of the middle of the window).

On Line 18, _`turtle.sety(-275)`_ sets the y position of the turtle character that we created in the code from Line 12. The position is set to -275 pixels (below the middle of the window). Together, Lines 17 and 18 place the turtle at my turtle house!

On Line 19, _`turtle.pendown()`_ puts the pen back down on the window, so that when it is moved, it will create a straight line from its current location to its next location.

To review, here are Lines 12-19 that edit and move the sprite:

> `turtle.shape("turtle")`

> `turtle.color("green")`

> `turtle.penup()`

> `turtle.setx(460)`

> `turtle.sety(-275)`

> `turtle.pendown()`

# Write Your Own Code

On Line 21, you'll see the code _`#TODO: Write a loop to go back and forth 5 times`_. You're going to add a loop that runs the same code five times. This line does not need to be uncommented because it is the instructions, not a part of the code. So, what's this loop I'm talking about?

> ### For Loop
>   
> A For loop is a group of code that will repeat as many times as possible as long as the condition is true. For example, let's say your condition is that the loop will run until your variable equals 10. If your variable is initially set to equal zero, and you add one to your variable each time the loop runs, then your loop runs 10 times. This saves you from writing those lines of code more than one time.

On Line 22, you'll see _`#To learn more about loops, follow the instructions on the wiki page`_. You're here! To learn more about Python For Loops, see this online articles:
* [Python For Loops - W3 Schools](https://www.w3schools.com/python/python_for_loops.asp)
* [Python For Loops - Geeks for Geeks](https://www.geeksforgeeks.org/python-for-loops/)
* [For loops in Python documentation](https://wiki.python.org/moin/ForLoop)

On Line 23, you're writing your first line of code! Since you are making a loop, you want to set the conditional statement first. Let me describe what a conditional statement is:

> ### Conditional Statement
>   
> Conditional statements check to see if your condition is true, such as _`for jellybean in range(5)`_, which assigns the number 0 to the _`jellybean`_ variable the first time, and then it adds 1 to the variable each time the loop runs. You exit the loop when _`jellybean`_ equals 5.

Inside of each conditional statement, there has to be a condition that can be either true or false (such as whether _`jellybean`_ is equal to 5). I'll explain what a condition is.

> ### Condition
>   
> A condition is a statement that is created by the programmer, which evaluates whether an action is true or false. For example, when we run an _``if``_ condition, we might check _`if tacos > 5`_.

You'll want to start your conditional statement (on Line 23), by typing the word _`for`_. This is a For loop. Then add a space (stay on the same line of code).

Next, you'll want to create a new variable, like I described earlier. It is helpful to name a variable based on its purpose. In this case, type in _`trip_number`_ as your variable name. 

Then add a space and type _`in range (5):`_

The number _`5`_ is for how many times you're running your loop. In this case, the turtle is going back and forth, to and from school, five times. Make sure you end your For loop statement with a colon!

Next, let me describe what the _`in`_ and _`range`_ functions mean, so you can use it for this challenge:

> ### In Range
>   
> A variable that you create, such as "trip_number" assumes that you start at 0 and are incrementing by one. This is because there is only one argument. Then, each time the loop runs, your variable will increase by one. In this case, you want to make 5 trips, so the way we write this in code is _`in range(5)`_.

Again, make sure you end the line with a colon. When you put all of these together, you will write _`for trip_number in range(5):`_ on Line 23.

Line 24, _`#TODO: In your loop, write the code to go to the school and then to get back`_, and Line 25, _`#(You can use your code you wrote from the instructions in the book!)`_, you are given more instructions on what code to write, including a suggestion to read this wiki page, to help you understand more about loops and the goal of this challenge. These lines do not need to be uncommented, as they are also not a part of the code that is being run.

For the code on lines 26-47, there are three important things to remember:

1. Always hit tab before writing your code.
2. There are two commands for each movement, one to turn the turtle character and one to move them forward.
3. When you get to a location on the map, start the next movement on another line leaving a blank line in between your last line of code and your next line of code. 

On Line 26, you want to start the first movement by giving the first command to the turtle character. Looking at the map, you see that the turtle character needs to turn left at a 180 degree angle. As a result, you would write, _`turtle.left(180)`_.

On Line 27, you want to continue the first movement by giving the second command to the turtle character. Looking at the map to get to the next location, the turtle character needs to move forward 510 pixels. As a result, you would write, _`turtle.forward(510)`_.

On Line 28, you leave it blank with no code as you have reached a location, completed a movement and are moving on to the second movement.

On Line 29, you want to start the second movement by looking at the map for the next location and giving the first command to the turtle character. When you look at the map, you see that the turtle character needs to first turn 90 degrees to the right. As a result, you would write, _`turtle.right(90)`_.

On Line 30, you want to continue the second movement by giving the second command to the turtle character. When you look at the map, you see that the turtle character needs to move forward 220 pixels. As a result, you would write, _`turtle.forward(220)`_.

On Line 31, you leave it blank with no code as you have reached a location, completed a movement and are moving on to the third movement.

On Line 32, you want to start the third movement by giving the turtle character its first command. Looking at the map, you will see that the character first needs to turn to the left 90 degrees. As a result, you would write, _`turtle.left(90)`_.

On Line 33, you want to continue the third movement by giving the turtle character its second command. Looking at the map, you will see that the character is facing the correct direction, but now needs to move forward 490 pixels. As a result, you would write, _`turtle.forward(490)`_.

On Line 34, since you are not at a location yet, you do not leave this line blank, you continue writing commands for this movement until you get to the next location which in this case is the school. The next command for the third movement as you are heading towards the school is to turn to the right 90 degrees. As a result, you would write, _`turtle.right(90)`_.

On Line 35, you continue the third movement, and now that you are facing the correct direction of the school, you just need to write the command that will make the turtle character move forward 250 pixels. As a result, you would write, _`turtle.forward(250)`_.

On Line 36, you leave it blank with no code as you have reached the school, completed a movement and are moving on to the fourth movement.

On Line 37, since you have reached the school, you want to write a commented note to make it clear at what point you have reached the school. Therefore, you would want to write _`#Reached the school, and then go back to the house`_ making sure the "#" is included before the line to make sure that it is not run in the code. This line should also be the same alignment (tab) as the previous lines.

On Line 38, you start the fourth movement which is moving the turtle character from the school back to the house. This movement will have six commands before reaching a location, so you can write Lines 38-42 with no blank spaces in between. The first command that you want to do is to turn the turtle character 180 degrees to the left. As a result, you would write, _`turtle.left(180)`_.

On Line 39, you want to continue the fourth movement, and write out the second command for the turtle character on its journey back to the house. You want to move the turtle character forward 250 pixels. As a result, you would write, _`turtle.forward(250)`_.

On Line 40, you want to continue the fourth movement, and write out the third command for the turtle character that is continuing its journey back to the house. It is facing in the wrong direction, so you want to turn the turtle character to the left 90 degrees. As a result, you would write, _`turtle.left(90)`_.

On Line 41, you want to continue the fourth movement, and write out the fourth command for the turtle character on its journey back to the house. It is now facing the correct direction, but it needs to move forward 490 pixels. As a result, you would write, _`turtle.forward(490)`_. 

On Line 42, you want to end the fourth movement with a fifth command that sets up the fifth movement. After the previous movement, the turtle character is now facing the incorrect direction, and so you want to turn it to the right 90 degrees.  As a result, you would write, _`turtle.right(90)`_.

On Line 43, you leave it blank with no code as you have reached a location, completed a movement and are moving on to the fifth movement.

On Line 44, you want to start the fifth movement with the first command for the turtle character. From Line 42, the turtle character is facing the correct direction, so it just needs to be moved forward 220 pixels. As a result, you would write, _`turtle.forward(220)`_.

On Line 45, you want to end the fifth movement with a second command that sets up the sixth movement. After the previous movement, the turtle character is now facing the incorrect direction, and so in order to get it to face the correct direction, you need to turn the turtle character to the left 90 degrees. As a result, you would write, _`turtle.left(90)`_.

On Line 46, you leave it blank with no code as you have reached a location, completed a movement and are moving on to the sixth movement.

On Line 47, you want to start the sixth, and final movement which has only one command. This command is to move the turtle character forward 510 pixels so it can get back to the house! As a result, you would write, _`turtle.forward`_(510).

On Line 48, _`#End the loop here`_, is not tabbed which means that the loop has ended and you are finished with the main part of the challenge! However, there is still one step left to do.

On Line 49, you leave it blank with no code to separate Line 48 from the end of the code. 

On Line 50, _`#This line stops the window from closing once we make it to the end`_, you are told what the final step of this challenge is, which is to stop the window from closing.

On Line 51, you write the code that accomplishes this goal. As a result, you would write, _`turtle.done()`_.

If you are running into issues, make sure that Lines 24-47 are all tabbed (indented to the right)!

Congratulations! You have made it to the house and back five times!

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
