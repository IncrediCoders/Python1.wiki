Let's begin your second challenge for level 1!

In this challenge, your goal is to go between back and forth Grafika's house and the school a total of five times.

# Explaining the Code

On Line 2, _`from init import *`_, this code imports the **init.py** file (which grabs the files from your folder)

On Line 3, _`import turtle`_ brings in the _`turtle`_ module, which includes a lot of code you can use (called methods). For example, you can tell the turtle which direction to go in (and how far to go), you can set the color and shape of the turtle, etc. 

On Line 6, _`SCREEN = turtle.Screen()`_ creates a new window for your turtle program.

On Line 7, _`SCREEN.title("Mapster Spacebook")`_ sets the title name ("Mapster Spacebook") for the window that we created in the last line of code.

On Line 8, _`SCREEN.setup(1280, 800)`_ sets the size of the window that we made in the code from Line 6.

On Line 9, _`SCREEN.bgpic(get_file("Assets/Background.gif"))`_ sets up our background image on the window. This image shows the map of the roads that you'll use, to move the turtle from my house to the school.

To review, here are Lines 6-9, which set up the window, the title of the window, set the size of the window, and put the background image in the window:

> `SCREEN = turtle.Screen()`

> `SCREEN.title("Mapster Spacebook")`

> `SCREEN.setup(1280, 800)`

> `SCREEN.bgpic(get_file("Assets/Background.gif"))`

# Moving the Turtle

On Line 12, _`turtle.shape("turtle")`_ creates a new turtle character using the code from the imported turtle class.

On Line 13, _`turtle.color("green")`_ changes the color of the turtle character created in the code from line twelve to green using the code from the imported turtle class.

On Line 16, _`turtle.penup()`_ lifts the pen off the window so when it is moved, it does not create any lines on the window.

On Line 17, _`turtle.setx(460)`_ sets the x position of the turtle character created in the code from Line 12to 460 pixels.

On Line 18, _`turtle.sety(-275)`_ sets the y position of the turtle character created in the code from Line 12 to -275 pixels.

On Line 19, _`turtle.pendown()`_ puts the pen back down on the window and when it is moved, and will create a line from its current location to its next locaton.

To review, here are Lines 12-19 that edit and move the sprite:

> `turtle.shape("turtle")`

> `turtle.color("green")`

> `turtle.penup()`

> `turtle.setx(460)`

> `turtle.sety(-275)`

> `turtle.pendown()`

On Line 21, _`#TODO: Write a loop to go back and forth 5 times`_ you should write (starting on a new line) the code to create a loop that repeats 5 times 

On Lines 22-25, _`#To learn more about loops, follow the instructions on the wiki page`_, _`#TODO: In your loop, write the code to go to the school and then to get back`_, and _`#(You can use your code you wrote from the instructions in the book!)`_

> ### Loop
>   
> A loop is a method that will repeat as many times as possible before the condition that started the loop is no longer true. 