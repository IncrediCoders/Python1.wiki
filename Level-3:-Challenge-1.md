![GitHubAvatar copy4](https://user-images.githubusercontent.com/127263132/234414346-2a67805a-cafa-4931-a782-59f8d39b0bda.png)

_**Annie Conda** added this page on March 15, 2023_

<br/>

Let's begin your first challenge for Level 3! 

You're going to add a score to the game, so you can try to get all the questions right. When the game ends, you'll display the score!

To find the Level 3 Challenge 1 code template, open the **Level 3** folder, the **Challenges** folder, and then the **Challenge 1** folder. If you're using VS Code, you should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassroomQuizChallenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/Challenges/Challenge1/ClassroomQuizChallenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

# Explaining the Code

On Line 1, _`from init import *`_ initializes the program by running the **init.py** file. This file includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 3, you'll see the comment, _`#We pull each line of text from the file into a list`_. As usual, comments don't do anything when you run the code (they just tell you information when you're looking at your files, so that you can remember what code does or explain what it does to someone else who is looking at the file). This comment tells you what you will be doing for the next line (for Line 4). In this case, you'll pull the text out of a file and put it into a list.

On Line 4, the code _`TRIVIA = read_file('Assets/Trivia.txt')`_ takes the trivia text from the file and puts it in the _`TRIVIA`_ list.

On Line 6, you'll see the comment, _`#We now have a list that holds our current question, correct answer, and the two wrong choices, in that order`_. This comment is explaining what Line 4 just did.

On Line 7, we also have another comment, _`#We use these variables to display text on the screen`_. 

On Line 8, _`question = TRIVIA[0]`_ creates the _`question`_ variable for the first quiz question. This game updates the _`question`_ variable each time that it asks a different trivia question. The code on Line 8 assigns the question text in the _`0`_ index position of the _`TRIVIA`_ list, to the _`question`_ variable. 

Remember, back on Line 4, you assigned every line from the **Trivia.txt** file into the _`TRIVIA`_ list, where each line from the TXT file is assigned to a different index number (such as _`TRIVIA[0]`_ and _`TRIVIA[1]`_). This means that the first line in the text file gets placed into the _`TRIVIA[0]`_ index position.

On Line 9, _`answer = TRIVIA[1]`_ creates the _`answer`_ variable and assigns text from the _`TRIVIA[1]`_ index position into the _`answer`_ variable. 

Note that the second line of text from the **Trivia.txt** file was assigned to the number _`1`_ index position in the _`TRIVIA`_ list. It's the correct answer to the first question.

On Line 10, _`wrong_choice_1 = TRIVIA[2]`_ creates the _`wrong_choice_1`_ variable. The text from the _`TRIVIA[2]`_ index position is assigned to the _`wrong_choice_1`_ variable. That's the third line of text from the **Trivia.txt** file and the first incorrect answer.

On Line 11, the code _`wrong_choice_2 = TRIVIA[3]`_ creates a variable for the second wrong choice (_`wrong_choice_2`_). The text from the _`TRIVIA[3]`_ index position is assigned to this _`wrong_choice_2`_ variable. That's the fourth line of text from the **Trivia.txt** file and the second incorrect answer. 

There is no code on Line 12 (just a space to divide the sections).

On Line 13, _`ANSWER_CHOICES = [answer, wrong_choice_1, wrong_choice_2]`_ creates a new list called _`ANSWER_CHOICES`_, using the variables that we just made on Lines 9-11. The first place in this _`ANSWER_CHOICES`_ list is the correct answer, the second place is the first wrong choice, and the third place is the second wrong choice.

On Line 14, you'll see the code, _`randomize_answers(ANSWER_CHOICES) #Shuffles the first set of answer choices`_. This randomizes where the answer and the wrong choices are when displaying the three choices to the user. This way, the user doesn't know where the correct answer is, and each time you play the game, the answers might be in a different order, so you can't memorize which position the correct answer was in, and also this way, the correct answer isn't always in the same position (such as at the top).

On Line 16, _`line_number = 0`_ creates the new variable _`line_number`_ and sets it to _`0`_. This variable is used to count the line number that the code is currently processing in the **Trivia.txt** file. The variable is used to know when you complete the trivia questions and then ends the game.

On Line 17, _`number_of_questions = 12`_ creates a new variable _`number_of_questions`_, which is the amount of questions that there are going to be in the game. In this case, the number of questions is set to 12.

On Line 18, you'll see the code comment, _`#TODO: Uncomment this line to add the variable of score`_. You'll uncomment the next line, Line 19, to add the "score" variable.

On Line 19, you'll see the code, _`#score = 0 #Records the correct answering`_. As the comment on Line 18 mentioned, make sure you remove the # hashtag at the front/left of the line. This allows the code to run. This line creates the _`score`_ variable and sets it to _`0`_.

On Line 21, _`display_intro_screen() #Displays the intro screen`_, the first part does what the second part (a comment) describes which is to display the intro screen which is the screen before the questions.

On Line 23, _`running = True`_, this creates a new variable, "running", setting it to "True" which means that the program is running.

On Line 25, _`#This displays the question screen until the last question or until the player closes the window`_, this is a commented line that will not run in the code but tells you what will happen in the next lines of code which is displaying the question screen until the last question or the player closes the window.

On Line 26, _`while running:`_, starts the while loop, and looking back to Line 23, which sets the variable "running" to true, this line means that the following code will run as long as running is true.

On Line 27, _`display_question(question, ANSWER_CHOICES) #Displays the new question and the three answer choices`_, as the comment describes, displays the new question and the three answer choices which is the starting screen for this game.

On Line 28, _`EVENTS = pygame.event.get()`_, sets the variable "EVENTS" to the list that came from pygame.

On Line 29, _`for event in EVENTS:`_, is a nested "for loop" which means it is a "for" loop within another loop, in this case within a "while" loop. The following code will run until there are no more events in the list "EVENTS".

On Line 30, _`if event.type == pygame.QUIT: #If the player clicks the Close button, it exits the game`_, is a nested "if" loop which means it is an "if loop" within another loop which similar to Line 29, it is within the "while" loop. This checks to see if the "type" of command in this list is "pygame.QUIT", if it is, then the program will quit out.

On Line 31, _`running = False`_, sets the variable "running" to False, originally it had been set to True.

On Line 32, _`mouse_position = pygame.mouse.get_pos()`_, sets the variable "mouse_position" to a function on pygame which tracks where your mouse is on the screen.

On Line 33, _`if event.type == pygame.MOUSEBUTTONDOWN: #If the player clicks the mouse`_, is another nested if loop which I described on Line 30, and this will be true whenever you click your mouse button down which be helpful for determining which answer is selected.

On Line 34, _`if answer_1_rect.collidepoint(mouse_position): #If the player clicks the 1st answer on the top`_, is another nested if loop which checks to see if the answer selected was the first answer on the top, if so it will run the code below it that is indented.

On Line 35, _` if ANSWER_CHOICES[0] == answer: #If it's the correct answer`_, is telling you that if the answer that you chose is correct, it will run the code below it that is indented.

On Line 36, _`#TODO: Uncomment this line to add 1 score`_, is a comment that instructs you to uncomment the "#score += 1" part on the next line.

On Line 37, _`#score += 1 #The player gets one score`_, uncomment the part "#score += 1" and it will give the player one score or one point.

On Line 38, _`display_codala(correct_a, "correct_text") #Displays codala and text for correct answer`_, this will display Codala with her text bubble saying that you got the correct answer.

On Line 39, _`else: #If it's an incorrect answer`_, the only part that is code is "else:" which implies that the answer first selected was incorrect.

On Line 40, _` display_codala(incorrect_a, "incorrect_text") #Display codala and text for incorrect answer`_, if the answer is incorrect, Codala will be displayed with a text bubble saying that you got the incorrect answer.

On Line 41, _`if answer_2_rect.collidepoint(mouse_position): #If the player clicks the 2nd answer`_, similar to Line 34, the program will read if the player selected the second answer from the top.

On Line 42, _` if ANSWER_CHOICES[1] == answer:`_, means that if that selection from Line 41 is correct, then the following indented code will run.

On Line 43, _`#TODO: Add 1 score`_, this is something for you to do! Look back to Line 37 for information on how to add one score.

On Line 45, _`display_codala(correct_b, "correct_text")`_, since this was the correct answer, Codala will be displayed with her text bubble saying that the player got the correct answer.

On Line 46, _`else:`_, implies that you got the wrong answer, and the following indented text will be run.

On Line 47, _`display_codala(incorrect_b, "incorrect_text")`_, since this was the incorrect answer, Codala will be displayed with her text bubble saying that the player got the incorrect answer.

On Line 48, _`if answer_3_rect.collidepoint(mouse_position): #If the player clicks the 3rd answer`_, checks to see if the player selected the third option from the top, and if they did, the program will run the following indented code.

On Line 49, _`if ANSWER_CHOICES[2] == answer:`_, if the answer that the player selected was correct, the following indented code will be run.

On Line 50, _`#TODO: Add 1 score`_, like in Line 34, what code should you write to add one score?

On Line 52, _` display_codala(correct_a, "correct_text")`_, since this was the correct answer choice, Codala will be displayed with her text bubble saying that the player got the correct answer.

On Line 53, _`else:`_, implies that the answer choice selected was incorrect, and will run the following indented code.

On Line 54, _`display_codala(incorrect_a, "incorrect_text")`_, since this was the incorrect answer choice, Codala will be displayed with her text bubble saying that the player got the incorrect answer.

# Write Your Own Code

Now we're going to tackle the parts where you wrote your own code!

First, let's go all the way back to Line 19. If you haven't yet, **remove the** _`#`_ hashtag so that the line runs. Without the _`#`_ symbol at the front of the line, the line should now look like this:

```python
score = 0 #Records the correct answering
```

That line creates the variable _`score`_ and assigns _`0`_ to it. It will later increment by one (the number one is added to it) each time the player gets an answer right!

On Line 56, _`#TODO: Check if it's the last question and display end screen with scores`_, instructs you to write the code for the case that the last answer from the top is the correct answer. 

On Line 57,_` #Modified from the check_if_last_question function in init.py`_, tells you that you can use the "check_if_last_question" function from init.py.

On Line 58, you first want to check to see if the number of questions is greater than or equal to that number times four (the number of questions) and the minus the number of questions (4). What functions from the past lines of code have you seen that can help you achieve this goal?

On Line 59, you want to display the end screen, what functions have you seen that will help you do that?

On Line 60, write _`#Display the final score on the end screen`_ to organize what you are doing and help you to know what the next lines of code will be.

On Line 61, what code should you write if your goal is to check if the score is equal to the number of questions? Think about the variables that have been used previously.

On Line 62, from Line 61 it is implied that the player got all the questions right! What variable should you set equal to the text that displays that the player got all of their answers right.

On Line 63, what function combines else and if? You want to start this line with this function and do the same thing as Line 61, except if the player got all of the answers wrong.

On Line 64, from Line 63 it is implied that the player got all the questions wrong. Looking back at Line 62, what can you change to make it reflect getting all the answers wrong as opposed to getting them all right?

On Line 65, since this is last statement, you can just write _`else:`_ which will be for any other case where the player got more than 0 and less than 12 answers correct.

On Line 66, you want to write out the code that will display the text that they got a certain amount of questions correct, and think about what can you change from Line 64 so it achieves this goal?

On Line 67, what code can you right to set the score text size to (200,90)?

On Line 68, using the pygame function, how do you update the score of the player?

On Line 69, write the code that uses the pygame function that gets the event.

On Line 70, use the "time.sleep" function to set the screen to show up for just five seconds before it turns off after the game has been played.

On Line 71, set the "running" variable to "False" so that the program does not run again.

On Line 73, _`#If it's the not the last question, we display the next question`_, is a commented line that describes if there are more than twelve questions, then line 74 will be displayed.

On Line 74, _`line_number, question, answer, ANSWER_CHOICES = move_to_next_question(TRIVIA, question, line_number, ANSWER_CHOICES)`_, displays the text for if there is more than twelve lines of code.

On Line 75, _`pygame.quit()`_, is the pygame function that quits out of the program.


# The Final Code

I included a solution file for Level 3, Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Classroom Quiz Challenge 1 - Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level3/ClassroomQuizChallenge1_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

## Take the Next Challenge!

Next, you can take on Level 3, Challenge 2! This is a challenge where you add in an incorrect answer that will create a total of four choices!

* [Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-2) 

## More Level 3 Resources

In addition to this Help page and the instructions for our Level 3 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 3: Help](https://github.com/CodaKids/Python1/wiki/Level-3:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 3: Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-3:-Challenge-1)** - On this page, I show you how to add a score to the game, so you can get all the questions right, then when the game ends, displaying the score.

* **[Level 3: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-3:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about the Classroom Quiz. 

* **[Level 3: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-3:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 3: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-3:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game you pick a character and an animal with your friend, then you flip a coin and if it lands on heads, you will act like your character and if it lands on tails, you will act like your animal!

* **[Level 3: Rewards](https://github.com/CodaKids/Python1/wiki/Level-3:-Rewards)** - If you completed the Classroom Quiz project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Bow Award digital download, to show off your accomplishment!


## Level 4

After you're completely done with Level 2 (did you do the challenges?), then it's time to move on to Level 4! While you read through Level 4 in your book, you can check out the resources from Sidewinder, as she teaches you how to build the Space Wars program:

* [Level 4: Space Wars: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-4:-Space-Wars:-All-Online-Resources)