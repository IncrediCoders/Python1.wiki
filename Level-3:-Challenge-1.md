Let's begin your first challenge for Level 3! 

You're going to...

To find the Level 3 Challenge 1 code template, open the **Level 3** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassroomQuizChallenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/Challenges/Challenge1/ClassroomQuizChallenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

# Explaining the Code

On Line 1, _`from init import *`_, initializes the program (init) and it will allow to use other information for the rest of the program.

On Line 3, _`#We pull each line of text from the file into a list`_, this is a comment that tells you what you will be doing for the next lines. In this case, you will put the text from the file into a list.

On Line 4, _`TRIVIA = read_file('Assets/Trivia.txt')`_, you are taking the trivia text from the file and putting in the "TRIVIA" list variable.

On Line 6, _`#We create a list of variables that holds the text for our current question, the correct answer, and`_, this is also a comment that continues onto Line 7, where I will describe what it means.

On Line 7, _`#the two wrong choices, in that order. We use this list to display text on the screen`_, and including the information from Line 6, saying that you will create a list variable that has the text from the file for the current question, the correct answer (Line 6), and the two wrong choices and it has to be in that order (Line 7).

On Line 8, _`question = TRIVIA[0]`_, you are creating a variable for the question which was the first task from Line 6, and setting it to the first place in the "TRIVIA" list you created on Line 4.

On Line 9, _`answer = TRIVIA[1]`_, you are creating a variable for the answer which was the second task from Line 6, and setting it to the second place in the "TRIVIA" list you created on Line 4.

On Line 10, _`wrong_choice_1 = TRIVIA[2]`_, you are creating a variable for the first wrong choice which was the third task from Line 7, and setting it to the third place in the "TRIVIA" list you created on Line 4.

On Line 11, _`wrong_choice_2 = TRIVIA[3]`_, you are creating a variable for the second wrong choice which was the fourth task from Line 7 and setting it to the fourth place in the "TRIVIA" list you created on Line 4.

On Line 13, _`ANSWER_CHOICES = [answer, wrong_choice_1, wrong_choice_2]`_, you are creating a new variable called "ANSWER_CHOICES" where the first place in this list is the correct answer, the second place is the first wrong choice, and the third place is the second wrong choice, all from the variables you created on Lines 9-11.

On Line 14, _`randomize_answers(ANSWER_CHOICES) #Shuffles the first set of answer choices`_, this randomizes where the answer, and the wrong choices are when displayed making it unknown to the user where the correct answer is.

On Line 16, _`line_number = 0`_, this creates a new variable "line_number" and sets it to ), which is the starting place for later when you go through each of the different lines.

On Line 17, _`number_of_questions = 12`_, this creates a new variable "number_of_questions" which is the amount of questions that there are going to be, in this case, the number of questions is set to 12.

On Line 18, _`#TODO: Uncomment this line to add the variable of score`_, you want to uncomment this line and add the "score" variable. Look back at Line 17 and the key parts to making a variable (variable name and what it set to)

On Line 19, _`#score = 0 #Records the correct answering`_, in continuation of Line 18, you want to set the score variable to 0.

On Line 21, _`display_intro_screen() #Displays the intro screen`_, the first part does what the second part (a comment) describes which is to display the intro screen which is the screen before the questions.

On Line 23, _`running = True`_, this creates a new variable, "running", setting it to "True" which means that the program is running.

On Line 25, _`#This displays the question screen until the last question or until the player closes the window`_,

On Line 26, _`while running:`_,

On Line 27, _`display_question(question, ANSWER_CHOICES) #Displays the new question and the three answer choices`_,

On Line 28, _`EVENTS = pygame.event.get()`_,

On Line 29, _`for event in EVENTS:`_,

On Line 30, _`if event.type == pygame.QUIT: #If the player clicks the Close button, it exits the game`_,

On Line 31, _`running = False`_,

On Line 32, _`mouse_position = pygame.mouse.get_pos()`_,

On Line 33, _`if event.type == pygame.MOUSEBUTTONDOWN: #If the player clicks the mouse`_,

On Line 34, _`if answer_1_rect.collidepoint(mouse_position): #If the player clicks the 1st answer on the top`_, 

On Line 35, _` if ANSWER_CHOICES[0] == answer: #If it's the correct answer`_,

On Line 36, _`#TODO: Uncomment this line to add 1 score`_,

On Line 37, _`#score += 1 #The player gets one score`_,

On Line 38, _`display_codala(correct_a, "correct_text") #Displays codala and text for correct answer`_,

On Line 39, _`else: #If it's an incorrect answer`_,

On Line 40, _` display_codala(incorrect_a, "incorrect_text") #Display codala and text for incorrect answer`_,

On Line 41, _`if answer_2_rect.collidepoint(mouse_position): #If the player clicks the 2nd answer`_

On Line 42, _` if ANSWER_CHOICES[1] == answer:`_,

On Line 43, _`#TODO: Add 1 score`_,

On Line 45, _`display_codala(correct_b, "correct_text")`_, 

On Line 46, _`else:`_

On Line 47, _`display_codala(incorrect_b, "incorrect_text")`_

On Line 48, _`if answer_3_rect.collidepoint(mouse_position): #If the player clicks the 3rd answer`_

On Line 49, _`if ANSWER_CHOICES[2] == answer:`_

On Line 50, _`#TODO: Add 1 score`_,

On Line 52, _` display_codala(correct_a, "correct_text")`_

On Line 53, _`else:`_

On Line 54, _`display_codala(incorrect_a, "incorrect_text")`_

On Line 56, _`#TODO: Check if it's the last question and display end screen with scores`_,

On Line 57,_` #Modified from the check_if_last_question function in init.py`_,

On Line 58,

On Line 59,

On Line 60,

On Line 61,

On Line 62,

On Line 63,

On Line 64,

On Line 65,

On Line 66,

On Line 67,

On Line 68, 

On Line 69,

On Line 70,

On Line 71,

On Line 72,

On Line 73, _`#If it's the not the last question, we display the next question`_

On Line 74, _`line_number, question, answer, ANSWER_CHOICES = move_to_next_question(TRIVIA, question, line_number, ANSWER_CHOICES)`_,

On Line 75, _`pygame.quit()`_,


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