Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

You'll want to make sure that your Level 2 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#1-play-the-game)** - To see how the final version of class introductions program looks like (after you go through the instructions), run the [Class Introduction](https://github.com/CodaKids/Python1/blob/master/Level2/ClassIntroductions.py) program.
1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!
1. **[Hints on Writing Code](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#3-hints-on-writing-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!
1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this game we will create an introduction program for our class (called class introductions). The class introductions include an image of our characters and a piece of text next to it to describe the character. Characters are your classmates and we introduce each character in one page. Our class introductions will have 12 pages, one for each student. In Challenge 1, you'll add two more students (total 14 introduction pages).

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 2 program - Class Introductions:

* [Class Introductions for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21118&authkey=AE3dq4Op2DCBxWs)
* [Class Introductions for Mac](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21116&authkey=AHzWO8xlVkFwqgA)
 
# 2. Glossary of Terms

Let's start with some definitions so that you know what all the words mean, that I've been telling you during class:

1. **ClassIntroductions.py**: This is the file that you'll use as your template. You should have downloaded the file and loaded it into Visual Studio Code. Here is the file on GitHub: [ClassIntroductions.py](https://github.com/CodaKids/Python1/blob/master/Level2/ClassIntroductions.py)
1. **Variable**: A variable in Python is like a drawer (a location where you can store values). You can put stuff into it, take something out of it, or change the value later. For example, the variable _`X`_ can have the value 10, but then you can change the value later to 15. In my messages to the class, I mentioned that you could have a variable named _`favorite_musician`_. You can assign a string to that variable, and set it to _`"Nine-Inch Snails"`_. Later, you can change the value of that variable to a different musician, like _`"Lady Baa-Baa"`_ instead. We refer to this as _assigning a new value_. For example, we put Annie's class introduction speech into the _`text_annie_conda`_ variable.
2. **Important variables**:
   * **current_character**: The classmate who is currently giving an introduction (where we display her intro text on the screen). We set Annie Conda's image in this variable first. On Line 33, you'll find the code that displays her image, _`current_character = annie_conda`_. This way, when you open the program, Annie's image is up, before you press any keys. Whenever you press a key to switch the classmate, you're changing the value of this variable (you're swapping in a different classmate's image).
   * **current_text**: The introduction text. We set Annie's introduction into this variable at the beginning. This way, Annie's intro speech appears on the screen, before you press any keys. Similarly, when you press a key to switch classmates, you are swapping in a different classmate's introduction text.
2. **Import**: In our _**ClassIntroductions.py**_ file, we import some code from the _**init.py**_ file on Line 1. We put extra code in this file that you don't need to write yourself. For Level 2, we import Pygame to give us some gaming functions. It also includes functions that load our image files, display text to the screen, set up the font that we use, and set up the size and placement of the images.
2. **Comments**: In software programming, a comment is a part of code that is added in order to explain what the code does. This way, the person reading your code, can know what changes to make and can learn from what you're doing. Comments don't run and don't have any impact on the program. Putting a hashtag (# symbol) at the beginning of a line of code will turn that line into a comment. You can comment out some lines of code to test individual pieces of the program to see if they work, and find where your problems are. For example, on Line 3, you can see _`#Loads the background and images`_. This is a comment to tell you what the following lines are doing (Lines 4-16).

2. **background**: We use this variable to store the background image. This way, you can change the image easily, in one place. 
2. **annie_conda**: This is our first variable for a character's image (where we store the picture of Annie). The image of Annie is shown on top of the background image.

2. **load_file()**: If you look at the init.py file, in Line 10 you can see this code:
```python
      def load_file(fileName):
```
 
   * This is a definition of a function called *`load_file`*. In the template file, you are calling this function on lines 4 to 16. For example, on line 4:
   >> This is a definition of a function called *`load_file`*. In the template file, you are calling this function on lines 4 to 16. For example, on line 4:
 
```python
      background = load_file("Assets/Background.png")
```
 
   * You call *`load_file`* and pass *`"Assets/Background.png"`* to this function and store the function's output in the *`background `* variable.
   * You call *`load_file`* and pass *`"Assets/Background.png"`* to this function and store the function's output in the *`background `* variable.

3. **Important variables**:
   * **event.type**: The keyboard event type, like pygame.QUIT and pygame.KEYDOWN. This tracks whether you're pressing the ESC key to quit the game or one of the number keys to select a classmate.
   * **event.key**: You use the keyboard event to select the classmate you want to talk. We first use this variable on Line 43. For example, if you press 1 on the keyboard, you select Annie Conda's introduction, and the 1 key gets captured into this variable.
4. **TODO Comment**: [Explain that Line 46 is a TODO comment, which shows where the instructions are in the book. In this case, the instructions are to remove the hashtag at the front of the next two lines of code, to uncomment them so that they run.]
4. **Select the different classmates**:
   * **event.key==pygame.K_1**: Choose Annie Conda by using the #1 key.
   * **event.key==pygame.K_2**: Choose Bayo Wolf by using the #2 key.
   * **event.key==pygame.K_3**: Choose Grafika Turtle by using the #3 key.
11. **Project**: This can be a description of a bunch of events, however, an example would be each of the Challenges you do in this level are projects.
12. **Main Variables**: These are the variables that hold the most information or at least the most important information that will be used throughout the project. 
13. **current_character**: This is a variable name, and it will return whatever character it has stored in its first position or value.
14. **current_text**: This is a variable name, and it will return whatever text it has stored in its first position or value.
18. **Image**: This is a representation of a certain thing, like the background for the challenges is a representation of the school map.
19. **Text**: This is information that is spoken by the characters in the challenges, it is a part of the overall project, but it is not code, and will print out exactly how it is written.
20. **.PNG**: This is a type of image which stands for portable network graphics.
21. **Functions**: This is a block of code that does something. A function usually performs one or more specific action(s), for example if a variable has value equal to 1, then a function for displaying its value would display the number 1. 
22. **Init/initialization**: This will give you the current variables to start with such as *`current_text`* and *`current_character`* that you can use throughout the project.

24. **While Loop**: You can use *`While`* statement to create a loop. The While Loop statement has two parts, first part is the word *`While`*, and second part is a condition. The section of code that is inside the While Loop runs repeatedly, as long as this condition is true. For exiting from this loop, you need to make this condition false. For example, in the game you can see `While running`, means that repeat the inside code as long as `running` is true. When you set `running = false`, you make the condition false, and break the loop.

25. **Event**: In programming and writing code world, event has a specific meaning. Event is an action and usually your code should react to this action or handle this action. In our game any action done by the player is an event such as clicking on an image, or pressing a key on the keyboard.

26. **pygame.quit()**: *`quit()`* is a pre defined function in the pygame package. When you say *`quit()`* it means that you are calling *`quit`* function. This piece of code, *`pygame.quit()`*, closes the program and you will quit the game by running this line of code.

27. **If Ladder**: This is a sequence of *`if`* statements. Each statement has a condition, and if the condition is qualified to true, the part of the code that is indented under that if condition runs. For example *`
if event.key == pygame.K_3:`* is an if condition or if statement. When you write some of these if statements sequentially in your code, it is called **If Ladder**.

# 3. Hints on Writing Code

My instructions get a little trickier as we go through Level 2 in the book. Eventually, I ask you to write your own code. This section gives you some hints on how to write your code!

After Line 51, in your [template file](https://github.com/CodaKids/Python1/blob/master/Level2/ClassIntroductions.py), I have you copy three lines of code. I included them in my message. Here they are again:

```python
if event.key == pygame.K_3:
    current_character = grafika_turtle
    current_text = text_grafika_turtle
```
This section assigns Key 3 to Grafika Turtle. It means if pressed key is equal to 3, then sets *`current_character`* variable to *`grafika_turtle`* and sets *`current_text`* variable to *`text_grafika_turtle`*.

After Line 56, your goal is to write code to add instructions for other students in the class. You should look at how I assigned key 1 for *`annie_conda`* and key 2 for *`bayo_wolf`*, then follow the same pattern by writing the keys for the following students:

* Intelli Scents - assign key 4
* Java Lynn - assign key 5
* Captain Javo - assign key 6
* Jitter Bug - assign key 7
* Paul Python - assign key 8
* Quackintosh - assign key 9
* SB Turtle - assign key 0
* Side Winder - assign key q
* Syntax Turtle - assign key w


For each student you have to write a piece of code similar to the code you already paste for Grafika Turtle. Let's call this piece "if condition piece".
Each if condition piece has three lines including an if condition to check the value of the key down, and two other lines to assigns appropriate values to *`current_character`* and *`current_text`* variables.

Take care to indent lines. Indentation of lines for the second and third line of each if condition piece is important.

# 4. The Final Code

I included a solution file for Level 2: Class Introductions. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Class Introductions Solution file](https://github.com/CodaKids/Python1/blob/master/Solutions/Level2/ClassIntroductions_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to add to your Class Introductions program and learn more! When you're done, you can move on to Level 3, the Classroom Quiz!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1):** Add the introduction for RAM and ROM and one for Amphib Ian, totaling 14 introductions!

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-2):** Instead of using an if/else ladder, you will put the text and images into a python list (it is a list of variables).


## More Level 2 Resources

In addition to this Help page and the instructions for our Level 2 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 2: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-2:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Class Introudctions. 

* **[Level 2: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-2:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 2: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-2:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer choose a noun for the variable to say in the story that they tell!

* **[Level 2: Rewards](https://github.com/CodaKids/Python1/wiki/Level-2:-Rewards)** - If you completed the Class Introductions project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment!

## Level 3

After you're completely done with Level 2 (did you do the challenges?), then it's time to move on to Level 3! While you read through Level 3 in your book, you can check out the resources from Mrs. Codala, as she teaches you how to build the Classroom Quiz program:

* [Level 3: Classroom Quiz: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-3:-Classroom-Quiz:-All-Online-Resources)

I hope you had fun learning about class introductions! This is something that is very important for all of the future levels! Enjoy!

-- Mrs. Scratcher