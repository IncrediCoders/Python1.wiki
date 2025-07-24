
![GitHubAvatar copy2](https://user-images.githubusercontent.com/127263132/235793207-73fa9b11-1e58-43ec-9001-2abf883b69b8.png)

_**Annie Conda** added this page on March 15, 2025_

<br/>

Let's begin your second challenge for Level 3!

In this challenge, you'll make the text more interactive, so that it highlights and changes color when you click an answer, depending on whether you got the answer right. If the answer is wrong, the text you clicked changes to red. If the answer is right, the text changes color to green!

To find the Level 3 Challenge 2 code template, open the **Level 3** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassroomQuizChallenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/Challenges/Challenge2/ClassroomQuizChallenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

# Explaining the Code

On Line 1, _`from init import *`_, initializes the program (_`init`_ is short for initialization). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 3, you'll see the comment, _`#We pull each line of text from the file into a list`_. As usual, comments don't do anything when you run the code (they just tell you information when you're looking at your files). This comment tells you what you will be doing for the next line (for Line 4). In this case, you will put the text from the file into a list.

On Line 4, the code _`TRIVIA = read_file('Assets/Trivia.txt')`_ takes the trivia text from the **Trivia.txt** file and puts it in the _`TRIVIA`_ list variable.

On Line 6, you'll see the comment, _`#We now have a list of variables that holds our current question, correct answer, and the two wrong choices, in that order`_. This comment continues onto another comment on Line 7, _`#We use these variables to display text on the screen`_. You will create a Python list that holds the text from the file for the current question (on Line 8), the correct answer (Line 9), and the two wrong choices (Lines 10-11).

The comments on Lines 6-7 are an example of using multiple lines of code for a code comment. This helps you explain a section of code, so that the reader can fix the code (if there's a bug), add features or capabilities to the code, or to copy the code for a different application (and save time in the process).

On Line 8, the code _`question = TRIVIA[0]`_ assigns the _`question`_ variable a spot in the _`TRIVIA[]`_ list for the current question. This is the question that the player will be asked on the screen. Line 8 sets the string of text (the question) to the first place in the _`TRIVIA`_ list that we created on Line 4. The first place in a Python list is the _`0`_ (zero) position.

On Line 9, the code _`answer = TRIVIA[1]`_ accesses the second place in the TRIVIA[] list, which is the correct answer to the question. (In the **Trivia.txt** file, the correct answer comes right after the question. We later will randomize the order of the three answers as they appear on the screen, so that the player won't know which one is the right answer, based on the order they're displayed.) Line 9 assigns the value to the _`answer`_ variable, so that it's clear what the answer is.

On Line 10, the code _`wrong_choice_1 = TRIVIA[2]`_ creates the _`wrong_choice_1`_ variable for the first of two wrong answers. (Every question has one correct answer and two wrong answers.) The code then assigns the #2 spot in the _`TRIVIA[]`_ list to the _`wrong_choice_1`_ variable. As I mentioned above, we do this so that we can randomize the order of the questions. (This way the questions will likely be in a different order almost every time that the player takes the quiz. So, the player can't memorize the order of the answers to know which answer is the correct answer.)

On Line 11, the code _`wrong_choice_2 = TRIVIA[3]`_ creates the _`wrong_choice_2`_ variable for the second wrong answer. The code assigns the #3 spot in the _`TRIVIA[]`_ list to the _`wrong_choice_2`_ variable. Because Python lists (and all arrays) start on spot #0, this is our fourth spot in the _`TRIVIA[]`_ list. (Back on Line 8, we assigned the #0 spot to the _`question`_ variable.)

On Line 13, the code _`ANSWER_CHOICES = [answer, wrong_choice_1, wrong_choice_2]`_ creates the new _`ANSWER_CHOICES`_ type list variable. 

**Type List Variable**: A type list variable is a type of variable that lets you list a few different items in it. It's a little like a list (or array), but you usually create it just for a few items that you won't need to revisit. In our case, we're putting three different variables in the _`ANSWER_CHOICES`_ type list variable. This is going to allow us to randomize (or mix up) the order of these three variables, so that when they appear on the screen, the player isn't going to know which one is the correct answer (at least not by memorizing the order of the answers). 

On Line 13, for the three variables that we add to the _`ANSWER_CHOICES`_ type list variable: The first place in this list is the correct answer, the second place is the first wrong answer, and the third place is the second wrong answer.

On Line 14, you'll see the code: _`randomize_answers(ANSWER_CHOICES) #Shuffles the first set of answer choices`_. This line randomizes the order of the answer and the two wrong choices, so that when the three answer choices are displayed on the screen, the player won't know which is the correct answer, based on the order of the answers.

Also, at the end of Line 14, you'll see the comment, _`#Shuffles the first set of answer choices`_. This is a common way to use comments in order to explain to the reader what that specific line of code does. That way, if someone opens up your code file, they can understand what's happening with each line of code. Not only does this help if they're trying to fix the code (like to fix a bug), but it's also helpful in case they want to reuse the code for another program. Not all lines of code (nor most lines of code) have a comment on the end like this one; usually just lines of code where the author thinks someone might need help understanding what the line does and why it exists.

On Line 16, the code _`line_number = 0`_ creates the new _`line_number`_ variable and sets it to _`0`_. This variable is used mostly by the **init.py** file to count the lines of the TXT file. The program uses this information to properly move on to the next question in the sequence and to find out when the game runs out of questions in the TXT file (because that's when the game ends).

On Line 17, the code _`number_of_questions = 12`_ creates the _`number_of_questions`_ variable, which sets the total number of questions in the game. This variable is mostly used by the **init.py** file to track when you run out of questions, in order to end the game. For this version of the game, we set the number of questions to 12.

On Line 19, you'll find the code _`display_intro_screen() #Displays the intro screen`_. The _`display_intro_screen()`_ function runs a block of code that lives in the **init.py** file. The block of code displays the intro screen until the player clicks near the "Click here to start" text to start the game.

On Line 21, the code _`running = True`_ creates the _`running`_ variable and sets it to the _`True`_ value. This means that the program (the main part of the game) is now running.

On Line 23, you'll find the code comment, _`#This while block runs the game until the player closes the window`_. This commented line describes what will be run in this _`while`_ block. The question screen will be shown, and then when you run out of questions, it displays the end screen, with a message from Mrs. Codala. The game ends when the player closes the window.

Line 23 is an example of including a code comment on its own line. This tells the programmers who are reading your file what the next section of code does, to give them more context. This information is helpful if they need to update the code.

On Line 24, the code _`while running:`_ starts a _`while`_ loop that runs the entire game. It displays each new question until the user closes the window or until the game runs out of questions. On Line 21, we set _`running`_ to the _`True`_ value, so all the code inside the _`while`_ loop continues running until the value of _`running`_ is changed to _`False`_ instead. That happens on Lines 28-29, when the player clicks the close button on the window. At the end of the file, on Line 94, if the game runs out of questions, then running is set to _`False`_ (in the **init.py** file). The _`while`_ loop stops running, so the screen doesn't refresh with new questions.

On Line 25, you'll find the code, _`display_question(question, ANSWER_CHOICES) #Displays the new question and the three answer choices`_. As the comment describes, the _`display_question()`_ function displays the new question and the three answer choices on the screen. Because this is a loop, this code runs for each new question, and it changes the screen each time, displaying the new questions and answers. This function is defined in the **init.py** file.

On Line 26, the code _`EVENTS = pygame.event.get()`_ sets the _`EVENTS`_ variable to the list that came from _`pygame.event.get()`_ function. The Pygame extension comes with functions like this one, that capture player clicks. Our code puts that information into the _`EVENTS`_ variable so that the program knows where the player clicked.

On Line 27, you'll see the code _`for event in EVENTS:`_ This is a nested _`for`_ loop, which means it is a _`for`_ loop within another loop. In this case, the _`for`_ loop is nested within our _`while`_ loop. The code that's in this _`for`_ block goes from Line 27 until the end of the file (Line 96). This block of code is going to run until there are no more events coming from the _`pygame.event.get()`_ function. The mouse-click events are stored in the _`EVENTS`_ list.

This loop can be thought of as a "for each" loop. It allows us to access every element in the _`EVENTS`_ list and assign it each time to the _`events`_ variable. This list runs once for each event that happens (such as a mouse click). 

On Line 28, you'll find the code, _`if event.type == pygame.QUIT: #If the player clicks the Close button, it exits the game`_. This _`if`_ statement checks to see if the user clicks the Close button on the window. If so, Line 29 runs, which closes the program and the window. You'll code like this in every Pygame-based Python game. Without these lines of code (Lines 28-29), the window wouldn't close when the player clicks the Close button on the window.

On Line 29, the code _`running = False`_ sets the variable _`running`_ to _`False`_ to exit the loop and close the game. The _`while`_ loop on Line 24 runs the game indefinitely, until _`running`_ is set to _`False`_.

On Line 30, the code _`mouse_position = pygame.mouse.get_pos()`_ sets the variable _`mouse_position`_ to a Pygame function that captures the coordinates of where your mouse is on the screen. The _`get_pos()`_ function stands for "get the position."

On Line 31, you'll find the code, _`if event.type == pygame.MOUSEBUTTONDOWN: #If the player clicks the mouse`_. This _`if`_ block (Lines 31-96) includes the rest of the code for the game. If the player doesn't click the mouse at that mouse coordinate position (determined on Line 30), then the _`while`_ loop runs again as the player moves the mouse to a new position.

On Line 32, you'll find the code comment, _`# Check to see if player has clicked on one of the possible answers`_. This comment uses a full line to explain what's required for the _`if`_ block (from Lines 33-92) to run. This _`if`_ block only runs if the player clicks one of the three possible answers.

On Line 33, you'll find the code, _`if answer_1_rect.collidepoint(mouse_position) or answer_2_rect.collidepoint(mouse_position) or answer_3_rect.collidepoint(mouse_position):`_ This line of code sets up the three embedded _`if`_ statements on Lines 34, 53, and 72. This line of code makes sure the player clicks on one of the three possible answers. This ensures that nothing happens unless the player clicks one of the answers. 

On Line 34, you'll find the code, _`if answer_1_rect.collidepoint(mouse_position): #If the player clicks the 1st answer on the top`_. This is a nested if statement that only runs if the player clicks the top answer. You might notice that the hitbox for each answer is a little bigger than the text, so that you can "miss the text" a little with your mouse and still get the desired result (of clicking the answer). 

On Line 35, you'll see the code, _` if ANSWER_CHOICES[0] == answer: #If it's the correct answer`_. Python checks to see if the first/top answer that the player chose is the correct answer. If it is the correct answer, then Python runs the code below it that is indented (the code in this _`if`_ block, on Lines 36-43). If the answer isn't right, Python skips ahead to the _`else`_ statement on Line 44.

On Line 36, you'll find the comment, _`#TODO: Uncomment these lines to add interactive effect`_. This comment instructs you to uncomment Lines 38-42. This is your first change to the code for this project!

**NEW CODE**: On Lines 38-42, you're going to remove the hashtags before those lines of code. For instructions, see the next section, "Write Your Own Code." So, we're skipping ahead to explain Line 43...

On Line 43, you'll see the code, _`display_codala(correct_a, "correct_text") # Displays the image of Mrs. Codala and her text for the correct answer`_. Since this was the correct answer choice, Mrs. Codala will be displayed with her text bubble saying that the player got the correct answer!

On Line 44, you'll find the code, _`else: #If it's an incorrect answer`_. If the player picked the first answer, and it's wrong, then the code block runs, including Lines 45-52. This code is going to display the image of Mrs. Codala with her text bubble saying that the player got the incorrect answer. You're going to write this code yourself!

# Write Your Own Code

Let's start this off with the code comment on Line 36, _`#TODO: Uncomment these lines to add interactive effect`_. On Lines 38-42, you're going to remove the hashtags before those lines of code.

On Line 37, you'll find the comment, _`# Change the color from blue to green`_. That's exactly what will happen when you make Lines 38-42 active! Because this block of code only runs if the user clicked the first answer (Line 34) and if it's correct (Line 35), then this block changes the blue text to green to visually show to the player that they got the answer right!

On Line 38, the code _`#answer_1_text = my_font.render(answer, True, (0,128,0))`_ is commented out, so that it doesn't run. 

* _**Delete the hashtag**_ (the pound symbol) from the front of this line to load the text for the first question into the _`answer_1_text`_ variable.

On Line 39, _**remove the hashtag**_ from _`#screen.blit(answer_1_text, answer_1_rect)`_ to uncomment this line so that it runs. This line creates the image for the text and the rectangle to be displayed, but they aren't visible on the screen yet.

On Line 40, _**remove the hashtag**_ from _`#pygame.display.update()`_ to uncomment and run the line of code. This line updates the display to show the question and the answer that was drawn on Line 39.

On Line 41, _**remove the hashtag**_ from _`#pygame.event.get()`_ to uncomment it. This line helps clear the queue of events so that we don't get extra clicks in the game before it's time. For example, if the player clicks a lot, then the clicks won't go on through the end of the question. This makes sure the players don't accidentally click an answer to the next question before they see it.

This is an issue in the main game (that you build using the book), which we're fixing for Challenge 1 and Challenge 2.

On Line 42, _**remove the hashtag**_ from _`#time.sleep(1)`_ to uncomment it. This line starts the timer to pause the game for one second, so that the player can see that the text changed color.

Lines 43-44 already have the code ready to go! But here's what's on those lines and what it does...

On Line 43, you'll see the code, _`display_codala(correct_a, "correct_text") # Displays the image of Mrs. Codala and her text for the correct answer`_. Since this was the correct answer choice, Mrs. Codala will be displayed with her text bubble saying that the player got the correct answer!

On Line 44, you'll find the code, _`else: #If it's an incorrect answer`_. If the player picked the first answer, and it's wrong, then the code block runs, including Lines 45-52. This code is going to display the image of Mrs. Codala with her text bubble saying that the player got the incorrect answer. 

On Line 45, you'll see the comment _`#TODO: Add the interactive effect`_. In the next lines of code, you will add the interactive effect described in the code comment on Line 46...

On Line 46, it says, _`# Change the color from blue to red`_. This code block will change the color from blue to red when it displays the text. The color is changed on Line 47.

On Line 47, you're going to change the color of the text from blue to red. This is a little similar to the code on Line 38. 

_**Type out the answer 1 variable**_:

```python
answer_1_text
```

Next, on the same line, _**add a space**_, _**type in the `=` equal symbol**_, _**add another space**_, and then _**type in this function**_:

```python
my_font.render()
```

In the parentheses on that line, you're going to add in three parameters. In the parentheses, _**type in these three arguments**_, and _**include a comma after the first two**_:

1. _`ANSWER_CHOICES[0]`_
2. _`True`_
3. _`(255,0,0)`_

The first argument displays the text in the _`0`_ position of the _`ANSWER_CHOICES[]`_ list, which is the first of the three answers. The second argument (_`True`_) tells the function to display this text. the third argument _`(255,0,0)`_ tells the program to make the text color red.

The final line of code looks like this:

```python
 answer_1_text = my_font.render(ANSWER_CHOICES[0], True, (255,0,0))
```

Line 48 is the exact same as Line 39! _**Copy Line 39 here**_, at the same indentation level as Lines 45-47. The _`screen.blit()`_ function creates the image for the text and the rectangle to be displayed, but they aren't visible on the screen yet.

Line 49 is the exact same as Line 40! _**Copy Line 40 here**_, at the same indentation level as Lines 45-48. This line updates the display to show the question and the answer that was drawn on Line 48.

Line 50 is the exact same as Line 41! _**Copy Line 41 here**_, at the same indentation level as Lines 45-49. This Pygame function clears out the queue of events, so that the player doesn't accidentally click into the answer for the next question before they can see it. This is an issue in the main game (in the book), which we're fixing for Challenges 1 and 2.

Line 51 is the exact same as Line 42! _**Copy Line 42 here**_, at the same indentation level as Lines 45-50. This line starts the timer to pause the game for one second, so that the player can see that the text changed color.

On Line 52, you'll see the code _`display_codala(incorrect_a, "incorrect_text") # Displays the image of Mrs. Codala and her text for the incorrect answer`_. Because this was the incorrect answer choice, the Mrs. Codala is displayed with her text bubble saying that the player got the incorrect answer.

On Line 53, you'll see the code _`if answer_2_rect.collidepoint(mouse_position): # If the player clicks the 2nd answer`_. Similar to Line 34, this _`if`_ block (Lines 54-71) runs if the player selected the middle answer (the second answer from the top).

On Line 54, you'll see the code _`if ANSWER_CHOICES[1] == answer:`_ If the answer that the player selected (the second answer) is correct, the following indented code will run (which is the rest of this _`if`_ block, Lines 55-62).

On Line 55, you'll find the comment, _`#TODO: Add the interactive effect`_. This is similar to the section of code that you uncommented on Lines 38-42. 

On Line 56, the code comment says, _`# Change the color from blue to green`_. That's what you're going to do next: you'll change the text from blue to green.

Line 57 is almost the same as Line 38. The only difference is that the variable at the beginning of the line is different, because this line of code displays the text on the second line (for the second answer).

_**Type in the answer 2 variable**_:

```python
answer_2_text
```

The rest of the line is the same as Line 38. You set the _`my_font.render()`_ function to the _`answer_2_text`_ variable. Just like in Line 38, _`(0,128,0)`_ is the RGB value for the green text. 

_**Type out the rest of the line of code, based on what you see in Line 38**_.

On Line 58, make sure your code is indented at the same levels as Lines 55-57. _**Type in**_ the _`screen.blit()`_ function. Inside the parentheses, _**type in**_ the _`answer_2_text`_ variable, add a comma and a space, and then _**type in**_ the _`answer_2_rect`_ variable. This is similar to Line 48, but the variables are for the second answer instead of the first answer. This function creates the image for the text and the rectangle to be displayed, but they aren't visible on the screen yet.

On Line 59, you're going to update the screen! Make sure you're still indented at the same level as Lines 55-58. _**Type or paste in the code rom Line 49**_, to update the screen with the now-green text. 

Line 60 is the same as Line 50. _**Type or paste in the code from Line 50**_ to clear out the queue of events. This function helps make sure the player doesn't accidentally click into the answer for the next question before they can see it. 

Line 61 is the same as Line 51. _**Type or paste in the code**_ from Line 51 to wait one second for the player to see that the color of the text changed from blue to green. You'd think that one second isn't long enough, but when you play the game, it's not too fast.

Line 62 is already written out for you! It displays the image of Mrs. Codala and the text (as part of that image) that tells the player they got the answer right! It's very similar to Line 43, but the _`correct_b`_ is different, because we have two different "correct" images and two different "incorrect" images. This gives the player a little variety.  

Line 63 indents to the left (at the same level as the if statement on Line 54) and is our _`else:`_ statement. This statement runs if Line 54 isn't true... if the player selected Answer 2 and it's not the right answer. Then all the lines that are indented under Line 63 will run. What do those lines do? We're going to change the color of the text from blue to red (like we did with the _`else`_ block on Lines 44-52). 

On Line 64, you'll find the indented comment, _`#TODO: Add the interactive effect`_. This comment describes the code you'll write next, on Lines 66-70.

On Line 65, you'll find the comment, _`# Change the color from blue to red`_. So there you go! Let's change the color from blue to red! Comments like these make it so that someone else can read your code and understand what's going on!

On Line 66, you're going to assign the _`my_font.render()`_ function to the _`answer_2_text`_ variable. It's very similar to Line 47, so take a look at that line first. Make sure you're indented at the same level as Lines 64-65. 
* _**Type in**_ the _`answer_2_text`_ variable. We're using this variable because we're rendering (or showing) the text for Answer 2.
* _**Add a space**_, _**type in**_ the _`=`_ equal symbol, and _**add another space**_. You're setting the new value of the _`answer_2_text`_ variable.
* Type in the _`my_font.render()`_ function. It's not just a clever name! This function renders (or displays) the font (which includes the text and color) for Answer 2.
* In the parentheses, you're going to pass in three arguments. _**Type them in**_:
   * _`ANSWER_CHOICES[1]`_ - This grabs the second answer from the list of answers in your text file. It's not the correct answer, because if it was, then it would have been displayed as the correct answer back in the _`if`_ block that starts on line 54.
   * _`True`_ - This argument means that it's ready to render. It's always used in this function.
   * _`(255,0,0)`_ - This is your new red color. It's the same argument that's used in Line 47, which also turns the text red.

Make sure you use commas between the arguments and end Line 66 with an end parenthesis. Here's what Line 66 should look like: _`answer_2_text = my_font.render(ANSWER_CHOICES[1], True, (255,0,0))`_

Next is Line 67! _**Copy (or paste) the code in from Line 58**_. Make sure the line is indented at the same level as Lines 64-66. The _`screen.blit()`_ function creates the image for the text and the rectangle to be displayed, but they aren't visible on the screen yet.

Next is Line 68! _**Copy (or paste) the code in from Line 59**_. Make sure the line is indented at the same level as Lines 64-67. This code will update the screen and change the color of the text from blue to red. 

Line 69 is the same as Line 60. _**Type or paste in the code from Line 60**_ to clear out the queue of events. Make sure the line is indented at the same level as Lines 64-68. This function helps make sure the player doesn't accidentally click into the answer for the next question before they can see it. 

On Line 70, the final step for this code block is to write out the code for a timer that lets the player see that the color of the text changed to red. The timer lasts for one second. _**Copy (or paste) the code in from Line 61**_. Make sure the line is indented at the same level as Lines 64-69. 

Line 71 is already written for you. The _`display_codala()`_ function displays the image of Mrs. Codala, letting the reader know that the answer wasn't correct, as well as the text that displays on the screen, "_That is incorrect_."

Lines 72-73 set up the next _`if`_ block, to check if the player clicks the third answer and it is the correct answer.

Line 74 let's you know that you'll need to write Lines 76-80, to change the answer text from blue to green. This line contains the comment, _`#TODO: Add the interactive effect`_.

Likewise, Line 75 has the comment, _`# Change the color from blue to green`_. It's valuable to include comments like this in your code so that anyone reading your code will understand what the _`if`_ block is doing.

Line 76 is very similar to Line 57. _**Copy the code from Line 57**_, but _**change the variable at the beginning**_ from _`answer_2_text`_ to _`answer_3_text`_ instead. The difference is because we're changing the color on the third answer instead of the second answer (like Line 57 does). The _`answer`_ argument in the function passes the line of text (into our _`answer_3_text`_ variable) that's the answer to the question from our text file. The _`(0,128,0)`_ function is what changes the color from blue to green.

Line 77 is very similar to Line 67. _**Copy the code from Line 67**_, but _**change the variables**_ from _`answer_2_text`_ and _`answer_2_rect`_ to _`answer_3_text`_ and _`answer_3_rect`_ instead. The _`screen.blit()`_ function creates the image for the text and the rectangle to be displayed, but they aren't visible on the screen yet.

Adding in this code should feel very repetitive! Each time you add an _`if`_ block for conditional logic, you're changing the code a little! But the code is very similar in each _`if`_ block. That might seem strange to repeat your code so much, but this challenge is helping you get used to these repetitive tasks and the process of copying and changing code. Why? Because developers write repetitive code a lot!

Even if it feels like you're repeating the same thing and not learning much, each time you copy and change the code for a new set of logic, you get even more familiar with the process of writing out similar logical blocks of code like this!

Line 78 is the same as Line 68! _**Copy (or paste) the code in from Line 68**_. Make sure the line is indented at the same level as Lines 74-77. This code will update the screen and change the color of the text from blue to green. (That rhymes! I'm a poet and didn't know it, and I only had to mention this line of code to show it!)

Line 79 is the same as Line 69. _**Type or paste in the code from Line 69**_ to clear out the queue of events. Make sure the line is indented at the same level as Lines 74-78. This function helps make sure the player doesn't accidentally click into the answer for the next question before they can see it. 

Line 80 is the exact same as Line 70! _**Copy (or paste) the code in from Line 70**_. Make sure the line is indented at the same level as Lines 74-79. This code adds a timer that lasts for one second of delay before running the next line of code. It lets the player see that the color of the text changed to green, which is the point of this challenge. It won't do us any good if we don't give the player a chance to see that we're changing the color of the answers! 

Line 81 is already in the file for you! The code _`display_codala(correct_a, "correct_text")`_ will bring up the image of Mrs. Codala and the text to tell the player that they got the answer right!

On Line 82, you'll see the code _`else:`_ An _`else`_ block runs when the _`if`_ statement/block isn't true. So, if the _`if`_ statement on Line 73 isn't true (if the third answer is not correct), then this _`else`_ block runs. 

In Python, an _`else`_ statement is tied to the last _`if`_ statement at the same indentation level. Let's look at an example.

If you write more than one _`if`_ statement and then an _`else`_ statement, then the _`else`_ statement only pairs with the last if statement:

```python
x = 3
if x > 5:
    print("Greater than 5")
if x < 5:
    print("Less than 5")
else:
    print("Not less than 5")
```

So, the _`else`_ statement is tied to the second _`if`_ statement, but not the first one. You'll also notice that the code isn't very useful or clear. 

Sometimes you'll see the logic in code and recognize that it's not very good. Then, you'll either need to fix it in a small way or in a larger way, where you rewrite the code for more direct, clear, and sometimes simple logic. By logic, we mean the flow or steps you take to get the result you want in the program. Basically, programming is like a big puzzle that you're trying to solve! You want to get your result (or your feature to behave the way you intend) in the best way possible.

If you want to work through multiple _`if`_ statements before you run the __`else`__ statement, then you'll use an _`if`_/_`elif`_/_`else`_ chain. Here's an example of running a few _`if`_ conditions through a chain:

```python
x = 10
if x > 15:
    print("Greater than 15")
elif x > 5:
    print("Greater than 5")
else:
    print("5 or less")
```

The example above uses an _`if`_ block and an _`elif`_ block, before you get to the _`else`_ block. That code uses the _`else`_ statement to let you know that your number in the _`x`_ variable is _`"5 or less"`_.

Back to the Challenge!

On Line 83, you'll see the comment, _`#TODO: Add the interactive effect`_. That's what you're going to do, for the last section of code that you'll add in this challenge!

Line 84 holds the comment, _`# Change the color from blue to red`_. Comments like this help you (and others) remember what a particular block of code is doing! That might not seem important (to document your code), but you have to revisit code a lot when you fix bugs, share code, or add features to your program. So, you want to make sure the person reading your code knows what everything does!

It's time to write some more code! This is your last code block, so let's get to it!

Line 85 is very similar to Line 66, which changed Answer 2 to red (because it was the wrong answer). This time, you're changing Answer 3 to red (because it's the wrong answer). It's time to copy some code and make two changes:

   * _**Copy the code from Line 66**_ and write it on Line 85. 
   * _**Change the variable**_ from _`answer_2_text`_ to _`answer_3_text`_ instead. This is because you're changing the text for Answer 3 instead of Answer 2. As you can see, this code assigns the _`my_font.render()`_ function to our variable. 
   * _**Change the number**_ _`1`_ in _`ANSWER_CHOICES[1]`_ to a _`2`_ instead, so that it now says _`ANSWER_CHOICES[2]`_ in the first argument (there are three arguments in the parentheses, separated by commas. This grabs the Answer 3 text in the third answer spot for the question. Remember that Python lists start at number _`0`_, so that's why number _`2`_ is the third spot in the _`ANSWER_CHOICES[]`_ list.

Those are your only two changes! The other two arguments in Line 85 are:
   * _`True`_ - This argument means that it's ready to render. It's always used in this function.
   * _`(255,0,0)`_ - This is your new red color. It's the same argument that's used in Line 47, which also turns the text red.

Line 86 is the same as Line 77! _**Type or paste the code in from Line 77**_. Make sure the line is indented at the same level as Lines 83-85. The _`screen.blit()`_ function creates the image for the text and the rectangle to be displayed, but they aren't visible on the screen yet.

Line 87 is the same as Line 78! _**Type or paste the code in from Line 78**_. I won't tell you to make sure the code is indented with the other lines in this code block, because you probably have that down now! (Oh, wait, I think I just told you again.) This code will update the screen and change the color of the text from blue to red.

Line 88 is the same as Line 79. _**Type or paste in the code from Line 79**_ to clear out the queue of events. This function helps make sure the player doesn't accidentally click into the answer for the next question before they can see it. 

Line 89 is the same as Line 80! _**Type or paste the code in from Line 80**_. This code adds a timer that lasts for one second of delay before running the next line of code. It lets the player see that the color of the text changed from blue to red, so that the player has a chance to see that we changed the color of the answer. 

You did it! You finished writing this code block!

# Explaining the Code

Now we're going to explain the last section of code!

On Line 90, the code _`display_codala(incorrect_a, "incorrect_text")`_ will display the image of Mrs. Codala and some screen text. Since this is part of the _`else`_ code block that runs when the third answer is incorrect, the image of Mrs. Codala and the text will tell the player that they got the answer wrong.

Line 91 shows the comment, _`# We move to the next question`_. This commented line tells you that the next line of code (Line 92) loads the next question into our variables to advance the quiz.

On Line 92, the code _`line_number, question, answer, ANSWER_CHOICES = move_to_next_question(TRIVIA, question, line_number, ANSWER_CHOICES)`_ sets up those variables for the next question in our quiz.

On Line 93, you'll see the comment, _`# Checks if it's the last question and display end screen`_. Be sure to remember to use code comments like this one to clarify any important steps in your code logic. This line returns True if there's at least one more question.
            
On Line 94, the code _`running = check_if_not_last_question(line_number, running, number_of_questions)`_ includes the _`check_if_not_last_question()`_ function, which checks if your question number is less than the limit (which is 12, in our _`number_of_questions`_ variable on Line 17). If it isn't the last question (it's question 11 or lower), then _`running`_ is set to true. If this is the last question (the 12th question), then _`running`_ is set false. This sets up Lines 95-96 to end the program. If you haven't reached the 12th question yet, the program will ignore Lines 95-96 and continue on to the next question (going back up through our loop).

Line 95 checks if _`running`_ is _`false`_. If it is _`false`_, Line 96 runs, which displays our end screen! An image of Mrs. Codala opens up, which tells you that you finished the game! 

If you want to make (and play) a version of the game that shows you your final score, try out [Level 3: Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-1) (if you haven't yet)!

# Next Steps

## More Level 3 Resources

In addition to this Help page and the instructions for our Level 3 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 3: Help](https://github.com/CodaKids/Python1/wiki/Level-3:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 3: Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-1)** - On this page, I show you how to add a score to the game, so you can get all the questions right, then when the game ends, displaying the score.

* **[Level 3: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-3:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about the Classroom Quiz. 

* **[Level 3: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-3:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 3: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-3:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game you pick a character and an animal with your friend, then you flip a coin and if it lands on heads, you will act like your character and if it lands on tails, you will act like your animal!

* **[Level 3: Rewards](https://github.com/CodaKids/Python1/wiki/Level-3:-Rewards)** - If you completed the Classroom Quiz project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Bow Award digital download, to show off your accomplishment!

## Level 4

After you're completely done with Level 3 (did you do the challenges?), then it's time to move on to Level 4! While you read through Level 4 in your book, you can check out the resources for how to build the Space Wars program:

* [Level 4: Space Wars: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-4:-Space-Wars:-All-Online-Resources)
