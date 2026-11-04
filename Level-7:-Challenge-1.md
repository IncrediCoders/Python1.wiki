<img src="https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Wiki%20Assets/Level_7/level7_chall-1_avatar.png" width="200"/>

_**Grafika Turtle** added this page on June 6, 2025_

<br/>

Let's begin your first challenge for Level 7!

You're going to add two more cards to each player's deck! This way, each player can switch between 5 cards instead of 3!

To find the Level 7 Challenge 1 code template, open the Level 7 folder, the Challenges folder, and then the Challenge1 folder. (In our GitHub repo, you can find the code template in the [Challenge1 folder](https://github.com/CodaKids/Python1/tree/IncrediCoders/Level7/Challenges/Challenge1).) You should already have the files ready to go (see [Set up the files](https://github.com/CodaKids/Python1/wiki/Set-up-the-files)). Open the [IncrediCards_Challenge1.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level7/Challenges/Challenge1/IncrediCards_Challenge1.py) file to build the program by following along with my instructions below!

# Explaining the Code

You should have your **IncrediCards_Challenge1.py** file loaded into your code editor.

On Line 1, _`from init import *`_ imports code from the **init.py** file, which sets up the game and includes the features and functions that you'll use throughout this game. The asterisk specifies that we're importing everything from the file.

Lines 4-23 create all the cards, including the primary variables for the cards. Then, we also create all the attributes for the cards... the names on the cards, the primary programming languages they use (we call these their "TechTypes"), the TechTypes that they are weak to, the TechTypes that they are strong/resistant to, their PNG file variables (such as _`annie_conda_img`_), and their TechType icon variables (such as _`icon_python`_). For example, on Line 4, we have the code, _`annie_conda = Card('Annie Conda', 'python', 'java', 'bash', annie_conda_img, icon_python)`_. Can you describe what content is in each variable?

On Line 25, the code _`DECK = []`_ creates the _`DECK`_ list. A list is a variable that's an array. You can put a lot of information into the one list, like other variables, strings, numbers, etc. It's just like how you can use multiple drawers in one filing cabinet. Each drawer is like a spot in that list. Annie mentioned this to Paul back in Level 3. 

And that's what we do in our code! Lines 28-47 append our variables into different spots in our _`DECK`_ list. Appending is adding each element (in this case Cards) to the end of our list. For example, on Line 44, _`DECK.append(viralmuto)`_ appends all the attributes (back from Line 20) into the one spot in the _`DECK`_ list.

On Line 49, _`random.shuffle(DECK)`_ shuffles the cards that are in the deck. This means that all the variables (the cards) that are in the _`DECK`_ list are arranged in a random order.

On Line 51, you'll see the code, _`class PlayScreen(GameState):`_ The game's play screen is one of a few different game states, which are like modes or screens, that the player can move between. Other game states are the welcome screen and the game over screen. This code creates and defines the PlayScreen class, which will be a fundamental building block of how this game operates.

> ### Class
>   
> A Class in programming is a reusable template to create objects with any attributes you would like. In this case, we have created a PlayScreen class to allow us to create a game state. These game states will change and allow us to transition our screen to victory or introduction game states.


In Lines 53-64, we pass the _`self`_ variable into our _`_init_()`_ function, to set up (or initialize) the play screen, with all the graphics on it. We are initializing our PlayScreen class by setting up variables to have default values for when we have to construct a Playscreen object in the future.

On Line 66, we define the _`start()`_ function, with the code, _`def start(self, players):`_ Lines 67-69 set up the _`self.players`_, _`self.player1`_, and _`self.player2`_ variables, so that we can use them later in the game. 

On Line 71, we set the active player to be the attacker. This is based on the coin toss that the players see, before they pick their cards.

On Line 72, we set the defender, which is the player who is going to be attacked for that turn.

**NEW CODE:** Next, you're going to update Lines 75-76. See the next section, "Write Your Own Code." Let's keep explaining the code for now.

On Lines 78-79, we display the players' health bars by assigning the players health bars to their initial values by calling the constructor. This is what visually shows how much life the players have left.

**NEW CODE:** Next, you're going to update some more code, on Lines 82-83. See the next section, "Write Your Own Code," for some guidance.

On Line 85, _`self.dialog_box = DialogBox((200,300), (X_CENTER-100, 50))`_ displays the dialog box in the middle of the screen, between the two players' cards. This is the box where the players will see the instructions and information about the game they're playing.

On Lines 87-92, you define the _`get_event()`_ function. It checks if the currently active player clicks the TechType Attack button or any of the On Deck cards.

On Lines 94-97, you define the _`button_action()`_ function. This function flips the coin when the active player clicks the TechType Attack button.

On Lines 99-152, you define the _`update()`_ function. This is the main function of the game. It updates the graphics on the screen, transitions between the players' turns, and it displays the messages that describe the results of each turn. 

Lines 109-112 determine with an _'if'_ statement if the player is currently attacking via flipping the coin.

Lines 114-116 set the cards equal to the current card if the player is currently attacking.

Lines 118-121 create the message to be displayed on screen to show what card and coin is doing during the turn.

Lines 122-134 create the message after the current player's card has attacked the defensive player's card based on how the coin flipped and how much damage was done.

Lines 150 check if there's a winner yet (if one of the players ran out of cards). Line 151 then assigns the winner, using the code _`winner.set_as_winner()`_. Line 152 (_`self.done = True`_) tells the play screen that there's a winner, and it needs to go to the victory screen.

Lines 154-156 define the _`flip_coin()`_ function. It randomly determines which side is up.

Lines 169-177 define the _`check_game_end()`_ function. It checks the status of both players. If one player survives, then we end the game (see Line 177).

Lines 179-196 define the _`draw()`_ function. It updates all of the graphics on the screen, for each new round.

On Lines 198-205, _`states = {}`_ declares a collection of states, or different screens that are needed for the game. This is also called a state machine, which provides the overall structure for the game logic. That includes any different modes or screens. It's a logical structure for your game code, where you don't need to put all your code into a loop to run the game.

> ### Dictionary
>   
> A Dictionary in programming is a type of list where there is a key and a value pair stored as a data structure. Just like an English dictionary, we look up a value and we get its corresponding definition(or value). In our example here, _`states`_ is a dictionary with "Title" as a key, and _`TitleScreen()`_ as the definition in the first index of this dictionary.

Line 199 enters the _`TitleScreen()`_ into the state machine, which is the screen you see when you start the game. Line 200 adds in _`GetNameScreen()`_, which is the screen where you enter in the names of the two players. Line 201 adds in the _`CoinFlipScreen()`_, which is where you flip a coin to see who goes first.

**NEW CODE:** On Line 202, the code comment says, "_`#TODO: Add a second argument (boolean True) to the ChooseHandScreen parameters`_". You're going to update the code on Line 203. See the next section, "Write Your Own Code," for some guidance.

Currently, Line 203 adds in _`ChooseHandScreen(DECK)`_, which is where you pick the card that you want to start with. Line 204 adds in PlayScreen(), which is the main game screen. And, finally, Line 205 adds in VictoryScreen(), which is the screen you go to when the game is over.

Line 208 is _`game = GameRunner(SCREEN, states, "Title")`_. It's the line that actually starts the game runner. Everything up to this line was all the setup, but the code starts running with this line.

# Write Your Own Code

On Line 74, in your **IncrediCards_Challenge1.py** file, you should see the code comment, _`#TODO: Update the card display data for both players (Hint: look at lines 587-626 in the init.py file)`_.

You're going to update Lines 75-76, to redraw the play screen. This will change the size and placement of the active cards (one for Player 1 and one for Player 2). This way, we can show the larger On Deck box, which will now start with four cards in it, instead of two.

As the comment's hint says, take a look at Lines 587-626 in the **init.py** file. You can click this link to go directly to that file, in our GitHub repo: [Level 7, Challenge 1 **init.py** file](https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Level7/Challenges/Challenge1/init.py)

On Line 75, you're going to change the variable that is the second argument in the _`CardDisplay()`_ function. _**Change the variable**_ _`player1_card_display_data`_ to the variable _`player1_card_display_data_challenge`_ instead. This changes the dimensions of the display so that we can fit five cards under Player 1's display instead of three cards.

On Line 76, you're going to change the _`player2_card_display_data`_ variable, which is the second argument in the _`CardDisplay()`_ function. Similar to what you did with Line 75, _**add the text**_ _`_challenge`_ to the end of the last variable.

Next, you're going to update Lines 82-83. See the code comment on Line 81, _`#TODO: Update the on deck data for both players (Hint: look at lines 628-679 in the init.py file)`_.

On Line 82, _**update the Player 1 On Deck data variable**_, which is the second argument in the _`OnDeck()`_ function. The new variable name includes _`_challenge`_ at the end of it, just like your changes to Lines 75-76. You can find the new variable name on Line 655 of the **init.py** file, which is on GitHub here: [Level 7, Challenge 1 **init.py** file](https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Level7/Challenges/Challenge1/init.py).

Similarly, on Line 83, _**update the Player 2 On Deck data variable**_. The new variable name is what you'd expect, based on your changes to Lines 75-76 and Line 82. The new variable name is on Line 668 of the **init.py** file.

For your final change you'll make, to get the extra two On Deck cards (one per character), take a look at the code comment way down on Line 202, of your **IncrediCards_Challenge1.py** file. The comment says, _`#TODO: Add a second argument (boolean True) to the ChooseHandScreen parameters`_.

On Line 203, inside the _`ChooseHandScreen()`_ initializer, you're going to add a second argument (in addition to the _`DECK`_ argument):
* Inside the parentheses, _**add a comma**_ after _`DECK`_ and _**then add a space**_. 
* _**Type in the argument**_ that activates the challenge form (that shows 5 cards instead of 3, on the ChooseHand screen). As the comment describes, type in _`True`_ as your argument. 

Remember, you can check the final code file in the repo, if you really get stuck. See the next section, below.

By the way, an _initializer_ is responsible for creating the ChooseHand screen (that's the screen at the beginning of the game, where you pick which card you want to start with). It's part of the state machine that we have (on Lines 198-206).

# The Final Code

I included a solution file for Level 7, Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [IncrediCards Challenge 1 - Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level7/IncrediCards_Challenge1_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

## Take the Next Challenge!

Next, you can take on Level 7, Challenge 2! This time you'll add a second attack option, the Coded Attack, which gives your cards special abilities!

* [Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-7:-Challenge-2) 

## More Level 7 Resources

In addition to this Help page and the instructions for our Level 7 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 7: Help](https://github.com/CodaKids/Python1/wiki/Level-7:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 7: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-7:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about the lessons we covered in Level 7. 

* **[Level 7: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-7:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 7: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-7:-Unplugged-Activity)** - In this game, we recreate the basic aspects of the IncrediCards game, but in real life! 

* **[Level 7: Rewards](https://github.com/CodaKids/Python1/wiki/Level-7:-Rewards)** - If you completed the IncrediCards project that we talked about in our text messages, then I set up this page to act as a reward. You can see some illustrations of how the art of the card game was made!
