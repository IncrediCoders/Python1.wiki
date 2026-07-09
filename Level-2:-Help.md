
![GitHubAvatar copy](https://user-images.githubusercontent.com/127263132/231368193-e779172b-f610-44b2-a025-6e96540134b1.png)

_**Mrs. Scratcher** added this page on March 14, 2025_

<br/>

Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

You'll want to make sure that your Level 2 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Class Introductions:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#1-play-the-game)** - To see how the final version of class introductions program looks like (after you go through the instructions), run the [Class Introduction](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level2/ClassIntroductions.py) program.
1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#2-glossary-of-terms)** - This list goes through the my instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!
1. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!
1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-2:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish coding the program first!

# 1. Play the Game

In our assignment, we'll be building the Class Introductions program. This is more of a program than a game, as you'll build an interactive application that lets you review and cycle through the introductions from your classmates. You can run the Class Introductions program to see what the finished application looks like before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games). 

In this program, we'll create an introduction project for our class (where we review our class introductions). The class introductions include an image of each classmate and a piece of text next to it to describe the student. We introduce each classmate in one page. Our class introductions will have 12 pages, one for each student. In Challenge 1, you'll add two more students (total 14 introduction pages).

You can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 2 program - Class Introductions:

* [Class Introductions for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21143&authkey=ACogyOiV_wTVf0E)
* [Class Introductions for Mac](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21116&authkey=AHzWO8xlVkFwqgA)

Here are the instructions on how to use the Level 2 program: [Level 2 Instructions](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games#level-2-class-introductions)
 
# 2. Glossary of Terms

Let's start with some definitions so that you know what all the words mean, that I've been telling you during class:

1. **`ClassIntroductions.py`**: This is the file that you'll use as your template. You should have downloaded the file and loaded it into Visual Studio Code. Here is the file on GitHub: [ClassIntroductions.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level2/ClassIntroductions.py)
1. **Variable**: A variable in Python is like a drawer (a location where you can store values). You can put stuff into it, take something out of it, or change the value later. For example, the variable _`X`_ can have the value 10, but then you can change the value later to 15. In my messages to the class, I mentioned that you could have a variable named _`favorite_musician`_. You can assign a string to that variable, and set it to _`"Nine-Inch Snails"`_. Later, you can change the value of that variable to a different musician, like _`"Lady Baa-Baa"`_ instead. We refer to this as _assigning a new value_. For example, we put Annie's class introduction speech into the _`text_annie_conda`_ variable.
1. **`current_character`**: The classmate who is currently giving an introduction (where we display her intro text on the screen). We set Annie Conda's image in this variable first. On Line 33, you'll find the code that displays her image, _`current_character = annie_conda`_. This way, when you open the program, Annie's image is up, before you press any keys. Whenever you press a key to switch the classmate, you're changing the value of this variable (you're swapping in a different classmate's image).
1. **`current_text`**: The introduction text. We set Annie's introduction into this variable on Line 34. This way, Annie's intro speech appears on the screen, before you press any keys. Similarly, when you press a key to switch classmates, you are swapping in a different classmate's introduction text.
1. **Pygame**: Pygame is a free, open-source Python library designed for building video games. It's written on the SDL (Simple DirectMedia Layer) library that allows users to create full-featured games that run on nearly every platform. We use Pygame extensively as a library to set up movement, collisions, and anything you would need to build a game!
1. **Import**: In our _**`ClassIntroductions.py`**_ file, we import some code from the _**`init.py`**_ file on Line 1. We put extra code in this file that you don't need to write yourself. For Level 2, we import Pygame to give us some gaming functions. It also includes functions that load our image files, display text to the screen, set up the font that we use, and set up the size and placement of the images.
1. **Initialization**: Initialization is the process of creating a state of objects in your program. This sets up code so that you can use it! Values are assigned to constructors so that our program can work with initial values.
1. **Comments**: In software programming, a comment is a part of code that is added in order to explain what the code does. This way, the person reading your code can know what changes to make and can learn from what you're doing. Comments don't run and don't have any impact on the program. Putting a hashtag (# symbol) at the beginning of a line of code will turn that line into a comment. You can comment out some lines of code to test individual pieces of the program to see if they work, and find where your problems are. For example, on Line 3, you can see _`#Loads the background and images`_. This is a comment to tell you what the following lines are doing (Lines 4-16).
1. **Image**: This is a representation of a certain thing, like how the background for the challenges is a representation of the school map.
1. **.PNG**: This is a type of image that stands for _portable network graphics_. It is often a low file size, so it is used in games like this.
1. **`background`**: We use this variable to store the background image. This way, you can change the image easily, in one place. 
2. **`annie_conda`**: This is our first variable for a character's image (where we store the picture of Annie). The image of Annie is shown on top of the background image.
2. **`load_file()`**: If you look at the **`init.py`** file, in Line 10 you can see the code, _`def load_file(fileName):`_ This is a definition of a function called _`load_file()`_. In the template file, you are calling this function on Lines 4 to 16. For example, on Line 4, in our **`ClassIntroductions.py`** file, it says _`background = load_file("Assets/Background.png")`_. You call the _`load_file()`_ function and pass the string _`"Assets/Background.png"`_ to this function. This stores the function's output in the _`background `_ variable. 
3. **`while` Loop**: You can use a _`while`_ statement to create a loop. The _`while`_ loop statement has two parts. The first part is the word _`while`_, and the second part is a condition. The section of code that is inside the _`while`_ loop runs repeatedly, as long as this condition is true. In order to exit the loop, you need to make this condition false. For example, in the game, the _`while running:`_ statement repeats the code inside of it, as long as `running` is true. When you set `running = false` (like if you close the program window), then you make the condition false, and you break the loop. (Python leaves the loop and goes on to execute any other lines in the code file.)
3. **Functions**: This is a block of code that does something. A function usually performs one or more specific action(s), for example if a variable's value is equal to 1, then a function for displaying its value would display the number 1. One example is the _`display()`_ function. A function is generally defined as a standalone block of code while a method is a code that is class or object specific. A function maybe look like `calculate_pi()` whereas a method would look like `math.calculate_pi()`.
3. **Event**: In programming, when writing code, an _event_ has a specific meaning. An event is an action that your code should react to. In our game, any action done by the player is an event, such as clicking on an image, or pressing a key on the keyboard.
3. **`for` Loop**: A `for` loop in programming is a control flow statement that executes everything in its block for a fixed number of times. For example, you can run the same code three times in a row. It is commonly used to iterate through data structures.
3. **`for event in EVENTS:`**: On Line 39, this _`for`_ loop iterates over the _`EVENTS`_ list, and it assigns each event element in the _`EVENTS`_ list to the variable _`event`_. A list is a group of items. In this case, it's the events that the user performs, like pressing a key on the keyboard. In the _`for`_ loop, we go through each item in this list, and we assign that event item to the _`event`_ variable, in order to check what event has happened.
3. **`event.type`**: The keyboard event type, like _`pygame.QUIT`_ (Line 40) and _`pygame.KEYDOWN`_ (Line 42). This tracks whether you're quitting the game (by pressing the ESC key or by clicking the Close button in the window) or whether you're pressing a key on the keyboard, to select a classmate.
3. **`event.key`**: You use the keyboard event to select the classmate you want to talk. We first use this variable on Line 43. For example, if you press 1 on the keyboard, you select Annie Conda's introduction, and the 1 key gets captured into this variable.
27. **`if` Ladder**: This is a sequence of *`if`* statements. Each statement has a condition, and if the condition evaluates to true, the part of the code that is indented under that if condition runs. For example, *`if event.key == pygame.K_3:`* is an if condition or if statement. When you write some of these if statements sequentially in your code, we call it an **`if` Ladder**.
4. **TODO Comment**: Line 46 is our first TODO comment, for this file. A TODO comment shows you where to write the code. In this case, the instructions are to remove the hashtag at the front of the next three lines of code (Lines 47-49). You will uncomment these lines so that they run.
4. **`event.key==pygame.K_1`**: Choose Annie Conda by using the #1 key.
4. **`event.key==pygame.K_2`**: Choose Bayo Wolf by using the #2 key.
4. **`event.key==pygame.K_3`**: Choose Grafika Turtle by using the #3 key.
4. **`current_character`**: This is a variable name, and it will return whatever character it has stored in its first position or value.
4. **`current_text`**: This is a variable name, and it will return whatever text it has stored in its first position or value.
4. **`pygame.quit()`**: *`quit()`* is a pre defined function in the pygame package. When you say *`quit()`* it means that you are calling *`quit`* function. This piece of code, *`pygame.quit()`*, closes the program and you will quit the game by running this line of code.

# 3. Advice on Writing the Code

My instructions get a little trickier as we go through Level 2 in the book. Eventually, I ask you to write your own code. This section gives you some hints on how to write your code!

After Line 51, in your [template file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level2/ClassIntroductions.py), I have you copy three lines of code. I included them in my message. Here they are again. Type these lines of code on Lines 52-54 in your file:

```python
if event.key == pygame.K_3:
    current_character = grafika_turtle
    current_text = text_grafika_turtle
```
This section checks to see if the player presses the **3** key. It means if the player presses the **3** key, then your code sets the *`current_character`* variable to *`grafika_turtle`* and sets the *`current_text`* variable to *`text_grafika_turtle`*. The result is that your program displays Grafika.

Make sure Lines 53 and 54 are indented under the **if** statement on Line 52. Note that Line 52 needs to have a colon at the end of it, to run the contents of the **if** statement. 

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

For each student you have to write a piece of code similar to the code you already pasted in for Grafika Turtle. Let's call this piece of code the _`if`_ block.
Each _`if`_ block has three lines: 
1. An _`if`_ condition to check if the value of the key that's pressed down is a specific key. 
2. The first line in the _`if`_ block assigns the character's image variable to the _`current_character`_ variable. 
3. The second line in the _`if`_ block assigns the character's text variable to the *`current_text`* variable.

For example, Lines 57-59 look like this:

```python
if event.key == pygame.K_4:
    current_character = intelli_scents
    current_text = text_intelli_scents
```

Make sure you indent the lines. It's very important to indent all lines under the _`if`_ condition (also called an _`if`_ statement), which is inside the _`if`_ block.

You'll find the character variables back up in your file, on Lines 5-16.

The keys use the same syntax for the Pygame key variable, so the **9** key is represented by the _`pygame.K_9`_ object, and the **W** key is represented by the _`pygame.K_w`_ object. 

# 4. The Final Code

I included a solution file for Level 2: Class Introductions. This file has all the code filled in. Make sure you try everything on your own first! Then, if you're stuck, you can take a look at the final code file to see what you did differently:

* [Class Introductions Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level2/ClassIntroductions_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish making this program first!

# Next Steps

Next, you can take on the two extra challenges to add to your Class Introductions program and learn more! When you're done, you can move on to Level 3, the Classroom Quiz! You might decide to do the challenges later, after you do more of the main tutorials from the book levels.

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1):** Add the introduction for RAM and ROM and one for Amphib Ian, totaling 14 introductions!

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-2):** Instead of using an if/else ladder, you will put the text and images into a Python list (it's a list of variables).

## More Level 2 Resources

In addition to this Help page and the instructions for our Level 2 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 2: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-2:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about variables, events, and if statements, in addition to what you're learning in our Class Introductions project. 

* **[Level 2: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-2:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 2: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-2:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer choose a noun for the variable to say in the story that they tell!

* **[Level 2: Rewards](https://github.com/CodaKids/Python1/wiki/Level-2:-Rewards)** - If you completed the Class Introductions project that we covered in class, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment! Make sure you complete the Level 2 project from the book first though!

## Level 3

After you're completely done with Level 2 (did you do the challenges?), then it's time to move on to Level 3! While you read through Level 3 in your book, you can check out the resources from Mrs. Codala, as she teaches you how to build the Classroom Quiz program:

* [Level 3: Classroom Quiz: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-3:-Classroom-Quiz:-All-Online-Resources)

<br>

I hope you had fun learning about class introductions! What you learned in this Level will be useful for all of the future levels! Enjoy!

-- Mrs. Scratcher