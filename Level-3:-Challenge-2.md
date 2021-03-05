Let's begin your second challenge for Level 3!

In this challenge, you are going to add a third fake answer to every question which will total 4 choices!

To find the Level 3 Challenge 2 code template, open the **Level 3** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassroomQuizChallenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/Challenges/Challenge2/ClassroomQuizChallenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

# Explaining the Code

On Line 1, _`from init import *`_, initializes the program (init). This includes code that sets up the file path for the images and text file, gets the fonts ready for this game, sets the window size, and loads the images. This statement allows you to use all the information in that file, for the rest of your program.

On Line 3, you'll see the comment, _`#We pull each line of text from the file into a list`_. As usual, comments don't do anything when you run the code (they just tell you information when you're looking at your files). This comment tells you what you will be doing for the next line (for Line 4). In this case, you will put the text from the file into a list.

On Line 4, the code _`TRIVIA = read_file('Assets/Trivia.txt')`_ takes the trivia text from the file and puts it in the "TRIVIA" list variable.

On Line 6, you'll see the comment, _`#We now have a list of variables that holds our current question, correct answer, and the two wrong choices, in that order`_. This comment continues onto another comment on Line 7.

On Line 7, we have the comment, _`#We use these variables to display text on the screen`_. and including the information from Line 6, saying that you will create a list variable that has the text from the file for the current question, the correct answer (Line 9), and the two wrong choices (Lines 10-11). It has to be in that order.

On Line 8, _`question = TRIVIA[0]`_, you are creating a variable for the question which was the first task from Line 6, and setting it to the first place in the "TRIVIA" list you created on Line 4.

On Line 9, _`answer = TRIVIA[1]`_, you are creating a variable for the answer which was the second task from Line 6, and setting it to the second place in the "TRIVIA" list you created on Line 4.

On Line 10, _`wrong_choice_1 = TRIVIA[2]`_, you are creating a variable for the first wrong choice which was the third task from Line 7, and setting it to the third place in the "TRIVIA" list you created on Line 4.

On Line 11, _`wrong_choice_2 = TRIVIA[3]`_, you are creating a variable for the second wrong choice which was the fourth task from Line 7 and setting it to the fourth place in the "TRIVIA" list you created on Line 4.

On Line 13, _`ANSWER_CHOICES = [answer, wrong_choice_1, wrong_choice_2]`_, you are creating a new variable called "ANSWER_CHOICES" where the first place in this list is the correct answer, the second place is the first wrong choice, and the third place is the second wrong choice, all from the variables you created on Lines 9-11.

On Line 14, _`randomize_answers(ANSWER_CHOICES) #Shuffles the first set of answer choices`_, this randomizes where the answer, and the wrong choices are when displayed making it unknown to the user where the correct answer is.

On Line 16, _`line_number = 0`_, this creates a new variable "line_number" and sets it to ), which is the starting place for later when you go through each of the different lines.

On Line 17, _`number_of_questions = 12`_, this creates a new variable "number_of_questions" which is the amount of questions that there are going to be, in this case, the number of questions is set to 12.

On Line 19, _`display_intro_screen() #Displays the intro screen`_, the first part does what the second part (a comment) describes which is to display the intro screen which is the screen before the questions.

On Line 21, _`running = True`_, this creates a new variable, "running", setting it to "True" which means that the program is running.

On Line 23, _`#This displays the question screen until the last question or until the player closes the window`_,

On Line 24, _`while running:`_,

On Line 25, _`display_question(question, ANSWER_CHOICES) #Displays the new question and the three answer choices`_,

On Line 26, _`EVENTS = pygame.event.get()`_,

On Line 27, _`for event in EVENTS:`_,

On Line 28, _`if event.type == pygame.QUIT: #If the player clicks the Close button, it exits the game`_,

On Line 29, _`running = False`_,

On Line 30, _`mouse_position = pygame.mouse.get_pos()`_,

On Line 31, _`if event.type == pygame.MOUSEBUTTONDOWN: #If the player clicks the mouse`_,

On Line 32, _`if answer_1_rect.collidepoint(mouse_position): #If the player clicks the 1st answer on the top`_, 

On Line 33, _` if ANSWER_CHOICES[0] == answer: #If it's the correct answer`_,

On Line 34, _`#TODO: Uncomment these lines to add interactive effect`_,

On Line 35, _`##Change color from blue to green`_,

On Line 36, _`#answer_1_text = my_font.render(answer, True, (0,128,0))`_,

On Line 37, _`#screen.blit(answer_1_text, answer_1_rect)`_,

On Line 38, _`#pygame.display.update()`_,

On Line 39, _`#pygame.event.get()`_,

On Line 40, _`#time.sleep(1)`_,

On Line 41, _`display_codala(correct_a, "correct_text") #Displays codala and text for correct answer`_

On Line 42, _`else: #If it's an incorrect answer`_,

# Write Your Own Code

On Line 43, _`#TODO: Add interactive effect`_,

On Line 44, _`#Change color from blue to red`_,

On Line 45, 

On Line 46,

On Line 47,

On Line 48,

On Line 49,

On Line 50, _` display_codala(incorrect_a, "incorrect_text") #Display codala and text for incorrect answer`_,

On Line 51, _`if answer_2_rect.collidepoint(mouse_position): #If the player clicks the 2nd answer`_

On Line 52, _`if ANSWER_CHOICES[1] == answer:`_

On Line 53, _`#TODO: Add interactive effect`_

On Line 54, _`#Change color from blue to green`_

On Line 55,

On Line 56,

On Line 57,

On Line 58,

On Line 59,

On Line 60, _`display_codala(correct_b, "correct_text")`_

On Line 61, _`else:`_

On Line 62, _`#TODO: Add interactive effect`_

On Line 63, _`#Change color from blue to red`_

On Line 64,

On Line 65,

On Line 66,

On Line 67,

On Line 68, 

On Line 69, _`display_codala(incorrect_b, "incorrect_text")`_

On Line 70, _`if answer_3_rect.collidepoint(mouse_position): #If the player clicks the 3rd answer`_

On Line 71, _`if ANSWER_CHOICES[2] == answer:`_

On Line 72, _`#TODO: Add interactive effect `_

On Line 73, _`#Change color from blue to green`_

On Line 74, 

On Line 75, 

On Line 76, 

On Line 77, 

On Line 78, 

On Line 79, _`display_codala(correct_a, "correct_text")`_,

On Line 80, _`else:`_,

On Line 81, _`#TODO: Add interactive effect`_,

On Line 82, _`#Change color from blue to red`_,

On Line 83, 

On Line 84,

On Line 85,

On Line 86,

On Line 87, 

# Copy the Code

On Line 88, _`display_codala(incorrect_a, "incorrect_text")`_, 
            
On Line 90, _`#Checks if it's the last question and display end screen`_, 
            
On Line 91, _`running = check_if_last_question(line_number, running, number_of_questions)`_, 

On Line 92, _`#If it's the not the last question, we display the next question`_

On Line 93, _`line_number, question, answer, ANSWER_CHOICES = move_to_next_question(TRIVIA, question, line_number, ANSWER_CHOICES)`_

On Line 94, _`pygame.quit()`_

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
