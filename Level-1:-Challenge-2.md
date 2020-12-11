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

On Lines 22-25, _`#To learn more about loops, follow the instructions on the wiki page`_, _`#TODO: In your loop, write the code to go to the school and then to get back`_, and _`#(You can use your code you wrote from the instructions in the book!)`_, we have given you resources, including this page about what a loop is and how to build one to accomplish the goal of going back and forth between the school and back to where you were.

> ### Loop
>   
> A loop is a method that will repeat as many times as possible before the condition that started the loop is no longer true. 

The _`from init import *`_ on Line 2, gave you a lot of helpful information that you will use to create the loop which includes loading the background and images, storing the character text into the variables, initializing the lists, adding characters and texts to those lists, and adding the characters into that list.

> ### Variables
>   
> A variable is a storage location paired with an associated symbolic name, which contains some known or unknown quantity of information referred to as a value.

On Line 26 is where you start your code. First you want to use the variable "running" and set that to true. This would look like: _`running = True`_. This will be the condition of the loop.

> ### Condition
>   
> A condition is a statement that is created by the programmer which evaluates actions in the program and evaluates if it's true or false

On Line 27, you want to use the variable "index_number" and set it to zero. This would look like: _`index_number = 0`_. This will store the value of the place that you currently are in the list.

On Line 28, you want to set-up the conditional statement. You want the loop to run while the variable "running" is true. To do, that you should write the code, _`while running`_

On Line 29, you want to be sure to make sure to hit tab first. This will make the code that you write on this line a part of the while loop which is what you want. On this line, you want to initialize the variable "current_character." You want to make this variable equal to value at the index (represented by the variable "index_number") of the list "CHARACTER". To do this, you want to write the code, _`current_character = CHARACTERS[index_number]`_. The value for a list name followed by parentheses [] is the value of the list at the specified spot in the parentheses. For example, in this case, the value for _CHARACTERS[index_number]_ is the value in the list at index "index_number" (whatever number value is assigned to the variable "index_number").

On Line 30, you want to be sure to make sure to hit tab first on this line as well. On this line, you want to initialize the variable "current_text." You want to make this variable equal to value at the index (represented by the variable "index_number") of the list "TEXT". To do this, you want to write the code, _`current_text = TEXT[index_number]`_.

On Line 31, you want to be sure to make sure to hit tab first on this line as well. On this line, you want to set up the display on the screen. There are three variables involved in the display, the "background", "current_text", and the "current_character." To do this, you will need to write the code, _`display(background, current_text, current_character) `_.

On Line 32, you want to be sure to make sure to hit tab first on this line as well. On this line, you want to create a new list, "EVENTS", that accesses the values in the pygame events file. To do this, you want to write the code, _`EVENTS = pygame.event.get()`_.



> ### Conditional Statement
>   
> Conditional statements perform different computations or actions depending on whether a programmer-specified condition evaluates to true or false.

> ### List
>   
> A list is a collection of values with an index equal to the total number of values in that list. For every index in a list, there is a value. 

> ### Initialize
>   
> To initialize means to set the value of a variable to something that starts the operation, in case constructing the loop.  