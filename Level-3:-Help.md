![GitHubAvatar copy2](https://user-images.githubusercontent.com/127263132/234413789-a5c15dcf-52c6-46c9-a32b-ba7ef714044d.png)


_**Annie Conda** added this page on March 15, 2023_

<br/>

Hello! This page will help you when you get stuck with the instructions I gave you on programming the Classroom Quiz game. Please make sure you go through the notes in the book first.

You'll want to make sure that your Level 3 files are loaded in Visual Studio Code. If you have any problems, please read the instructions at [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your Classroom Quiz game:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-3:-Help#1-play-the-game)** - Run the complete Classroom Quiz game, to see what the final version looks like (after you go through the instructions).
2. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-3:-Help#2-glossary-of-terms)** - This list goes through the instructions I sent you, and it explains every term and idea in depth, one topic at a time, as I bring it up in the book!
3. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-3:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, I ask you to write your own code. Still stuck? Well, here are some hints on how to write the code!
4. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-3:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see [Play the Game](https://github.com/CodaKids/Python1/wiki/Level-3:-Help#1-play-the-game)). Check out my code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

In this Classroom Quiz game, you can run the game to see what the finished game looks like before you build it (or while you're building it). You can see the full instructions on how to download and run the game at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games). 

In this game, we will create a quiz for our class (called Classroom Quiz) to examine how well you know your classmates (the characters). The quiz includes an intro page, question page, and an end page. In the question page, we will show the question and its three answer choices for the player to choose from. All the questions are about information on the characters and there is only one correct answer for each question.

You can run the program to see what the finished game looks like before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games). 

Here are the downloads to run the Level 3 program – Classroom Quiz:
* [[Classroom Quiz for Windows | https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21139&authkey=AFIKfka4Pi8jnP0]]
* [[Classroom Quiz for Mac | https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21117&authkey=AMfdMoLYA8AvBC8]]

Here are the instructions on how to play the Level 3 game: [Level 3 Instructions](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games#level-3-classroom-quiz)


# 2. Glossary of Terms

1. **`ClassroomQuiz.py`**: This is the file that you'll use as your template. You should have downloaded the file and loaded it into Visual Studio Code. Here is the file on GitHub: [ClassroomQuiz.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/ClassroomQuiz.py)
1. **`init.py`**: This is the file that contains the settings of the layout and format for the game, and other functions for more operations to be used in `ClassroomQuiz.py`. 
3. **`Trivia.txt`**: This is the file that contains multiple sets of questions and their three answer choices. Every four lines contain a question, its correct answer, and two wrong answers.
4. **List**: This is a Python data structure that stores a collection of values, like numbers, words or variables. For example, the `TRIVIA` list below is storing the text (strings).
5. **`TRIVIA` list**: This is the list we create for storing the questions and answers from the `Trivia.txt` file, line by line.
6. **`TRIVIA[0]`**: This is how we get the first value from the `TRIVIA` list. `0` is an index, and the index of every list starts from number 0.
7. **`wrong_choice_1`**: This is the variable for the first wrong answer choice of the current question.
8. **`wrong_choice_2`**: This is the variable for the second wrong answer choice of the current question.
9. **`question = TRIVIA[0]`**: This is an assignment that copies the first value from the `TRIVIA` list to the variable for the current question.
10. **`answer = TRIVIA[1]`**: This is an assignment that copies the second value from the `TRIVIA` list to the variable for the correct answer.
11. **`wrong_choice_1 = TRIVIA[2]`**: The variable for the first wrong answer is copied from the third value of the `TRIVIA` list.
12. **`wrong_choice_2 = TRIVIA[3]`**: The variable for the second wrong answer is copied from the fourth value of the `TRIVIA` list.
13. **if-else**: In if-else statements of Python conditions, the `if` statement contains the block of statements that will be executed under the `if` expression, when the expression is true. The `else` statement contains the other block of statements that will be executed under the `else` expression, when the expression is not true. The syntax is like this:
```python
if expression:
   statements
else:
   statements
```
14. **`mouse.get_pos()`**: This is a pre-defined function in the mouse module of the `pygame` package, which we use to get the mouse cursor position. 
15. **`collidepoint()`**: This is another pre-defined function in the `pygame` package, which we use to test if a point is inside a rectangle.
16. **`if answer_1_rect.collidepoint(mouse_position)`**: This is the `if` expression that checks whether the mouse position is inside the rectangle of the text of our first answer choice (when the player clicks the answer).
17. **Function and its parameter(s)**: A function can be computing or executing one or more jobs. The parameter(s) can be a variable, number, or string that is passed into the function. 
18. **`display_codala(correct_a, "correct_text")`**: `display_codala()` is a function that displays an image of Mrs. Codala and the text letting the player know whether the answer is correct or not, which is determined by the parameters when we call the function. In this line of code, `correct_a` is the variable for the image `CorrectAnswerA`, and "correct_text" is the string for the `if` condition that will display the text, “That is correct”. Here, we call the function with these parameters to let the player know that the answer choice is correct. (We already wrote this function in the `init.py` file.) 
19. **`else:`** The _`else:`_ statement on Line 43 provides an alternative if the _`if`_ statement isn't true. For an _`else`_ statement to run, it must be indented at the same level as the _`if`_ statement above it. In this case, the _`if`_ statement is on Line 41. If the _`else`_ statement is not indented at that level, then your code will not run properly. The code won't throw any errors about the improper indentation, so you should look out for this possibility, if your program isn't running like it should.

# 3. Advice on Writing the Code

This section provides some hints on how to write your code!

After Line 37, in your [template file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/ClassroomQuiz.py), **uncomment Lines 38-39**, to make the _`else`_ statement that run when the answer is incorrect. Line 39 displays Mrs. Codala's reaction and the text for an incorrect answer.

To uncomment code, you delete/remove the hashtag symbols at the front (or left side) of the code on the line.

Here are what Lines 38-39 look like without the hashtags at the front of the lines:

```python
else: 
    display_codala(incorrect_a, "incorrect_text") 
```

This if-else statement from Line 32 to 37 is for the first answer choice. After Line 39, there are two "TODO"s for you to copy the first statement for the second and third answer choices. Don't forget to change the answer number to the according one for the variable names.

* `answer_1_rect` - Answer Choice 1
* `answer_2_rect` - Answer Choice 2
* `answer_3_rect` - Answer Choice 3

**NOTE**: On Line 43, make sure you indent the _`else:`_ statement to line up with the _`if`_ statement from Line 41 (and not Line 40). The structure should look the exact same as the _`if`_ statement and block from Line 32. If the lines are not indented properly, then the code won't work!

# 4. The Final Code

I included a solution file for Level 3: Classroom Quiz. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Classroom Quiz Solution file](https://github.com/CodaKids/Python1/tree/IncrediCoders/Solutions/Level3/ClassroomQuiz_Solution.py)

 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to add to your Classroom Quiz program and learn more! When you're done, you can move on to Level 4, the Space Wars game!

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-1):** Add a score to the game, so you can try to get all the questions right. When the game ends, display the score!

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-2):** Make the text of the answer choices turn red and green to show which one is the correct answer, as a visual feedback effect.

## More Level 3 Resources

In addition to this Help page and the instructions for our Level 3 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 3: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-3:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating a Classroom Quiz. 

* **[Level 3: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-3:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 3: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-3:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer chooses a noun for the variable to say in the story that they tell!

* **[Level 3: Rewards](https://github.com/CodaKids/Python1/wiki/Level-3:-Rewards)** - If you completed the Class Introductions project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment!

## Level 4

After you're completely done with Level 3 (did you do the challenges?), then it's time to move on to Level 4! While you read through Level 4 in your book, you can check out the resources from SideWinder, as she teaches you how to build the Space Wars game:

* [Level 4: Space Wars: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-4:-Space-Wars:-All-Online-Resources)

I hope you had fun learning about Classroom Quiz! This is something that is very important for all of the future levels! Enjoy!

-- Annie

