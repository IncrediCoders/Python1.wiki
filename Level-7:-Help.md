Hello, Posse team! It's us, Grafika and Syntax, to help you make a card game! This page is to help you, in case you get stuck with the instructions that I gave you in the courtyard. First, make sure you read all the texts that I sent you, which are compiled in Level 7 of the book! (You know, the Python Adventures book that chronicles our first week of school and our adventures with Cryptic Creeper? That's the book!)

Next, you'll want to make sure that your Level 7 files are loaded in Replit or in Visual Studio Code. If you have any problems, please read the instructions at [Set up the Replit online editor](https://github.com/CodaKids/Python1/wiki/Set-up-the-Replit-online-editor) or, for Visual Studio Code, see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files).

Here are the different sections on this page to help you out with your IncrediCards game:

1. **[Play the Game](https://github.com/CodaKids/Python1/wiki/Level-7:-Help#1-play-the-game)** - See the final version of the IncrediCards game (what it looks like after you go through the instructions).

1. **[Glossary of Terms](https://github.com/CodaKids/Python1/wiki/Level-7:-Help#2-glossary-of-terms)** - This list goes through the instructions we sent you, and it explains every term and idea in depth, one topic at a time, as we bring it up in the book!

1. **[Advice on Writing the Code](https://github.com/CodaKids/Python1/wiki/Level-7:-Help#3-advice-on-writing-the-code)** - Eventually, in the book, we ask you to write your own code. If you get stuck, these hints will help you out!

1. **[The Final Code](https://github.com/CodaKids/Python1/wiki/Level-7:-Help#4-the-final-code)** - After you're done, it might not work the way you expected, or it might not work the same as our version (see Play the Game). Check out our final code to see what you missed! IMPORTANT: Please don't cheat yourself! Finish the game first!

# 1. Play the Game

You're going to build this IncrediCards game (if you haven't already).

But first you can run the program to see what the finished program looks like, before you build it (or while you're building it). You can see the full instructions on how to download and run the program at [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

Here are the downloads to run the Level 7 game - IncrediCards:

* [IncrediCards for Windows](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21118&authkey=AE3dq4Op2DCBxWs)
* [IncrediCards for Mac](https://onedrive.live.com/download?cid=81D6E8E81E7CDB2C&resid=81D6E8E81E7CDB2C%21116&authkey=AHzWO8xlVkFwqgA)

# 2. Glossary of Terms

Let's start with some definitions so that you know what all the words mean. These map to those text messages that we sent you, which you'll find in Level 7 of the book:

1. **`from init import`**: This code imports the **init.py** file, which sets up the game and includes the features and functions that you'll use throughout this game.

2. **`Card()`**: This is the function that loads in the card for each of the objects. The variables for these cards will be assigned to this function. 

2. **`'Annie Conda'`**: The first parameter in the _`Card()`_ function, is the name of that card. On Line 4, _`'Annie Conda'`_ is the argument that we pass into the function. We use the name 'Annie Conda' in the game, when we describe who's turn it is.

3. **'python'**: The second parameter is the card's TechType. On Line 4, we assign _`'python'`_ as Annie Conda's TechType.

4. **'java'**: The third parameter is the card's weakness TechType. On Line 4, we assign _`'java'`_ as Annie Conda's weakness. (It's the weakness of all cards that are of the Python TechType.) For example, if a Java card attacks Annie's card, then she loses one additional health (a total of four health, instead of three). 

5. **'bash'**: The fourth parameter is the card's resistance TechType. On Line 4, we assign _`'bash'`_ as Annie's resistance. For example, if a Bash card attacks Annie, then she loses one less point of health (she loses two health instead of three).

6. **`annie_conda_img`**: The fifth parameter represents the card's image. It's the card that appears on the screen for the current variable/character.

6. **`icon_python`**: The sixth (and final) parameter is the card's icon. The icon shows the card's TechType. For Annie Conda, it's the Python icon.

7. **`DECK = []`**: As I (Grafika) mentioned, this code (on Line 26) creates the _`DECK`_ list. Other programming languages call it an array. You're going to be adding each card's variable to another spot in the list. Then we can shuffle the order of the cards.

7. **`.append`**: This is the function that adds something to a list. For example, on Line 29, _`DECK.append(annie_conda)`_ adds what is in the variable _`annie_conda`_ into the _`DECK`_ list. We use this to deal out the cards to the players.

8. **random.shuffle(DECK)**: This is a function and code command that shuffles the cards that are in the deck. In the code, this means that all the variables (cards) in the list _`DECK`_ are arranged in a random order. 
 
9. **GameScreen(GameState)**: The game screen is one of a few different game states which are kind of like modes or screens that the player switches between.

10. **Class**: You can organize your program in sections so that you do not have to repeat the code, and you can then call the class when you need (in Python it's an object). In others words a class is a template that creates a new object and might include methods and variables. 

11. **self**: This is an argument that we use to set what you see on the screen, for example, _`self.tech_attack_button`_. 

12. **update()**: This function updates all aspect of the game, including player information and gameplay.

13. **if self.attacking**: This code command sets who is attacking and defending during the current turn. 


# 3. Advice on Writing the Code

My instructions get a little trickier as we go through Level 7 in the book. Eventually, I ask you to write your own code. This section gives you some hints on how to write your code!

On Line 1, similar to the other challenges, this will import the code from the "init.py" file

On Lines 3-23, all the cards for all of the characters are created with their name, attack strengths and weaknesses, and an image of them. All the characters included are:

1. Annie Conda
2. Bayo Wolf
3. Captain Javo
4. Cryptic Creeper
5. Emily Airheart
6. Grafika Turtle
7. Intelli-Scents
8. Java Lynn
9. Jitter Bug
10. Justin Timbersnake
11. Mrs. Scratcher
12. Paul Python
13. Queen Cobra
14. Ram and Rom
15. Sidewinder
16. Syntax Turtle
17. Viralmuto
18. Virobotica
19. Virobots
20. Woodchuck Norris

On Line 25, a new list _`DECK[]`_ is created

On Lines 27-47, each variable or card that was made on Lines 3-23 are put into the list _`DECK[]`_ that was just created on Line 25

On Line 49, the deck is randomly shuffled with the cards using the "shuffle" function

On Lines 51-64, this sets up all the features to the "self" function, and sets up the display and other stuff around it before actually starting the game which will happen in the next section

On Lines 66-85, this section is the start of the game, once all of the cards are labeled and in the deck list. First, update the card display data for both players (Hint: look at lines 585-624 in the init.py file), then, update the on deck data for both players (Hint: look at lines 626-677 in the init.py file) this is the coding that you do on your own.

On Lines 87-92, this uses the "on deck" function and the self.attacking command that will get the current event or card for both player one and for player two

On Lines 94-97, this is the function for the button or the coin, labeling its sides, and what each of the sides means if the coin flips to that side and returning true or false accordingly

On Lines 99-112, the functions included in this section are mainly updates, where the health bar, on deck, and message are all updated, then, the flipping coin function is called resulting in either _`self.flipping`_ or _`self.attacking`_

On Lines 114-120, this is the function for attacking a card with a card, and this if statement displays the message of what attack is being done

On Lines 122-152, this is the commands and functions of what happens when the players picks a card or uses a card. This function specifically checks for a "heads" from the next function which is the coin flip and displays the message of the result. Then, assigns the appropriate health deductions and then goes to the next turn

On Lines 154-156, this is the function that returns the result of the coin flip, either heads or tails based on the number that was randomly generated

On Lines 158-167, this is the function that will switch who the active player is, or whose turn it is in the game, and return true or false accordingly

On Lines 169-177, there is a check to see if the game has ended. It checks the status of both players, and if one player surviving then the game is ended

On Lines 179-196, it starts with the functions that draw a card from the deck. Then, it goes through each of the possible options with the card that is chosen. This is specifically using the "draw" and the "surface" functions

On Lines 198-206, the state or the display of the game is stored, this includes the title, names, and coin flip and also there is a second argument for the "choose hands" parameter that is true

On Line 208, the game ends and the final screen is a display of the stats and other information that happened during the game

# 4. The Final Code

I included a solution file for Level 7: IncrediCards. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [IncrediCards Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level7/IncrediCards_Solution.py)
 
> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

Next, you can take on the two extra challenges to build the IncrediCards and learn more! 

## Take the Challenges!

1. **[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-7:-Challenge-1):** In this challenge, you are going to add two more cards to each player's deck, so that you can switch between five cards (instead of three cards).

2. **[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-7:-Challenge-2):** In this second challenge, you are going to add a second attack option, the Coded Attack (which has special abilities, like to get an extra turn).

## More Level 7 Resources

* **[Level 7: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-7:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game,

* **[Level 7: Rewards](https://github.com/CodaKids/Python1/wiki/Level-7:-Rewards)** - If you completed the IncrediCards program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT** Award digital download, to show off your accomplishment!

* **[Level 7: IncrediCards - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-7:-IncrediCards:-All-Online-Resources)** - Return back to the main Level 7 page, with all our online resources!

## Level 7

After you're completely done with Level 6 (did you do the challenges?), then it's time to move on to Level 7! While you read through Level 7 in your book, you can check out the resources from **CHARACTER**, as he teaches you how to build the IncrediCards program:

* [Level 7: IncrediCards - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-7:-IncrediCards:-All-Online-Resources)

Syntax and I love to make card games like IncrediCards! hope you had fun learning about it too!

--Grafika and Syntax Turtle

