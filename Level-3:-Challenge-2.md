Let's begin your second challenge for Level 3!

In this challenge, you are going to add a third fake answer to every question which will total 4 choices!

To find the Level 3 Challenge 2 code template, open the **Level 2** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassroomQuizChallenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level3/Challenges/Challenge2/ClassroomQuizChallenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!



from init import *

#We pull each line of text from the file into a list
TRIVIA = read_file('Assets/Trivia.txt')

#We now have a list that holds our current question, correct answer, and the two wrong choices, in that order
#We use these variables to display the text on the screen
question = TRIVIA[0]
answer = TRIVIA[1]
wrong_choice_1 = TRIVIA[2]
wrong_choice_2 = TRIVIA[3]

ANSWER_CHOICES = [answer, wrong_choice_1, wrong_choice_2]
randomize_answers(ANSWER_CHOICES) #Shuffles the first set of answer choices

line_number = 0
number_of_questions = 12

display_intro_screen() #Displays the intro screen

running = True 

#This displays question screen until the last question or the player closes the window
while running:
    display_question(question, ANSWER_CHOICES) #Displays the new question and the three answer choices
    EVENTS = pygame.event.get()
    for event in EVENTS:
        if event.type == pygame.QUIT: #If clicks the close button, it exits the game
            running = False
        mouse_position = pygame.mouse.get_pos() 
        if event.type == pygame.MOUSEBUTTONDOWN: #If the player clicks the mouse
            if answer_1_rect.collidepoint(mouse_position): #If the player clicks the 1st answer on the top
                if ANSWER_CHOICES[0] == answer: #If it's the correct answer
                    #Uncommented these lines to add interactive effect
                    #Change color from blue to green
                    answer_1_text = my_font.render(answer, True, (0,128,0))
                    screen.blit(answer_1_text, answer_1_rect)
                    pygame.display.update()
                    pygame.event.get()
                    time.sleep(1)
                    display_codala(correct_a, "correct_text") #Displays codala and text for correct answer
                else: #If it's an incorrect answer
                    #Add interactive effect
                    #Change color from blue to red
                    answer_1_text = my_font.render(ANSWER_CHOICES[0], True, (255,0,0))
                    screen.blit(answer_1_text, answer_1_rect)
                    pygame.display.update()
                    pygame.event.get()
                    time.sleep(1)
                    display_codala(incorrect_a, "incorrect_text") #Display codala and text for incorrect answer
            if answer_2_rect.collidepoint(mouse_position): #If the player clicks the 2nd answer
                if ANSWER_CHOICES[1] == answer: 
                    #Add interactive effect
                    #Change color from blue to green
                    answer_2_text = my_font.render(answer, True, (0,128,0))
                    screen.blit(answer_2_text, answer_2_rect)
                    pygame.display.update()
                    pygame.event.get()
                    time.sleep(1)
                    display_codala(correct_b, "correct_text")
                else:
                    #Add interactive effect
                    #Change color from blue to red
                    answer_2_text = my_font.render(ANSWER_CHOICES[1], True, (255,0,0))
                    screen.blit(answer_2_text, answer_2_rect)
                    pygame.display.update()
                    pygame.event.get()
                    time.sleep(1)
                    display_codala(incorrect_b, "incorrect_text")
            if answer_3_rect.collidepoint(mouse_position): #If the player clicks the 3rd answer
                if ANSWER_CHOICES[2] == answer: 
                    #Add interactive effect
                    #Change color from blue to green
                    answer_3_text = my_font.render(answer, True, (0,128,0))
                    screen.blit(answer_3_text, answer_3_rect)
                    pygame.display.update()
                    pygame.event.get()
                    time.sleep(1)
                    display_codala(correct_a, "correct_text")
                else:
                    #Add interactive effect
                    #Change color from blue to red
                    answer_3_text = my_font.render(ANSWER_CHOICES[2], True, (255,0,0))
                    screen.blit(answer_3_text, answer_3_rect)
                    pygame.display.update()
                    pygame.event.get()
                    time.sleep(1)
                    display_codala(incorrect_a, "incorrect_text")

            #Checks if it's the last question and display end screen
            running = check_if_last_question(line_number, running, number_of_questions)
            #If it's the not the last question, we display the next question
            line_number, question, answer, ANSWER_CHOICES = move_to_next_question(TRIVIA, question, line_number, ANSWER_CHOICES)
pygame.quit()

## More Level 3 Resources

In addition to this Help page and the instructions for our Level 3 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 3: Help](https://github.com/CodaKids/Python1/wiki/Level-2:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 3: Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1)** - On this page, I show you how to add the instruction for RAM and ROM and one for Amphib Ian, totaling 14 class introductions.

* **[Level 3: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-2:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Class Introudctions. 

* **[Level 3: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-2:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 3: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-2:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer choose a noun for the variable to say in the story that they tell!

* **[Level 3: Rewards](https://github.com/CodaKids/Python1/wiki/Level-2:-Rewards)** - If you completed the Class Introductions project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment!

## Level 4

After you're completely done with Level 3 (did you do the challenges?), then it's time to move on to Level 4! While you read through Level 4 in your book, you can check out the resources from Mrs. Codala, as she teaches you how to build the Classroom Quiz program:

* [Level 4: Space Wars: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-4:-Space-Wars:-All-Online-Resources)
