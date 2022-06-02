It's time for your second challenge for Level 7!

Hopefully, Challenge 1 wasn't too hard. :)

For this challenge, you're going to add a second attack option to the game, the Coded Attack! First, you always delivery one hit of damage to the opponent card. This is important, because unlike the TechType Attack, you're guaranteed to deliver this one point of damage!

The Coded Attack also gives your card a special ability, if you get Heads on the coin flip! 

**What are the Coded Attack special abilities?**

What that special ability is, depends on the card. Each card has one of these special abilities (if the coin lands on Heads):

1. You deliver an extra hit, totaling two damage. 
2. You get another turn! 
3. You get one health back. 
4. You make your opponent get Tails in their next turn!

To find the Level 7 Challenge 2 code template, open the Level 7 folder, the Challenges folder, and then the Challenge2 folder. (In our GitHub repo, you can find the code template in the [Challenge2 folder](https://github.com/CodaKids/Python1/tree/IncrediCoders/Level7/Challenges/Challenge2).) You should already have the files all set up and ready to go (see [Set up the files](https://github.com/CodaKids/Python1/wiki/Set-up-the-files)). Open the [IncrediCards_Challenge2.py](https://github.com/CodaKids/Python1/blob/IncrediCoders/Level7/Challenges/Challenge2/IncrediCards_Challenge2.py) file to build the program, by following along with my instructions below!

# Explaining the Code

You should have your **IncrediCards_Challenge2.py** file loaded into your code editor.

======= The following information needs to be checked/updated. It's from the Challenge 1 explanations.

On Line 1, _`from init import *`_ imports code from the **init.py** file, which sets up the game and includes the features and functions that you'll use throughout this game. The asterisk specifies that we're importing everything from the file.

**NEW CODE:** On Line 4, we have our first _`#TODO`_ code comment! See the next section, "Write Your Own Code" below, with instructions on how you're going to add two more parameters to each character card's function. They are the Coded Attack special attack type and the name of the Coded Attack. For now, let's keep explaining the code that's already in the file!

Lines 5-24 create all the cards, including the primary variables for the cards. Then, we also create all the attributes for the cards... the names on the cards, the primary programming languages they use (we call these their "TechTypes"), the TechTypes that they are weak to, the TechTypes that they are strong/resistant to, their PNG file variables (such as _`annie_conda_img`_), and their TechType icon variables (such as _`icon_python`_). For example, on Line 4, we have the code, _`annie_conda = Card('Annie Conda', 'python', 'java', 'bash', annie_conda_img, icon_python)`_. Can you describe what content is in each variable?

On Line 25, the code _`DECK = []`_ creates the _`DECK`_ list. A list is a variable that's an array. You can put a lot of information into the one list, like other variables, strings, numbers, etc. It's just like how you can use multiple drawers in one filing cabinet. Each drawer is like a spot in that list. Annie mentioned this to Paul back in Level 3. 

And that's what we do in our code! Lines 28-47 append our variables into different spots in our _`DECK`_ list. For example, on Line 44, _`DECK.append(viralmuto)`_ appends all the attributes (back from Line 20) into the one spot in the _`DECK`_ list.

On Line 49, _`random.shuffle(DECK)`_ shuffles the cards that are in the deck. This means that all the variables (the cards) that are in the _`DECK`_ list are arranged in a random order.

On Line 51, you'll see the code, _`class PlayScreen(GameState):`_ The game's play screen is one of a few different game states, which are like modes or screens, that the player can move between. Other game states are the welcome screen and the game over screen.

In Lines 53-64, we pass the _`self`_ variable into our _`_init_()`_ function, to set up (or initialize) the play screen, with all the graphics on it.

On Line 66, we define the _`start()`_ function, with the code, _`def start(self, players):`_ Lines 67-69 set up the _`self.players`_, _`self.player1`_, and _`self.player2`_ variables, so that we can use them later in the game.

On Line 71, we set the active player to be the attacker. This is based on the coin toss that the players see, before they pick their cards.

On Line 72, we set the defender, which is the player who is going to be attacked for that turn.

**NEW CODE:** Next, you're going to update Lines 75-76. See the next section, "Write Your Own Code." Let's keep explaining the code for now.

On Lines 78-79, we display the players' healthbars. This is what visually shows how much life the players have left.

**NEW CODE:** Next, you're going to update some more code, on Lines 82-83. See the next section, "Write Your Own Code," for some guidance.

On Line 85, _`self.dialog_box = DialogBox((200,300), (X_CENTER-100, 50))`_ displays the dialog box in the middle of the screen, between the two players' cards. This is the box where the players will see the instructions and information about the game they're playing.

On Lines 87-92, you define the _`get_event()`_ function. It checks if the currently active player clicks the TechType Attack button or any of the On Deck cards.

On Lines 94-97, you define the _`button_action()`_ function. This function flips the coin when the active player clicks the TechType Attack button.

On Lines 99-152, you define the _`update()`_ function. This is the main function of the game. It updates the graphics on the screen, transitions between the players' turns, and it displays the messages that describe the results of each turn. 

Lines 150 check if there's a winner yet (if one of the players ran out of cards). Line 151 then assigns the winner, using the code _`winner.set_as_winner()`_. Line 152 (_`self.done = True`_) tells the play screen that there's a winner, and it needs to go to the victory screen.

Lines 154-156 define the _`flip_coin()`_ function. It randomly determines which side is up.

Lines 169-177 define the _`check_game_end()`_ function. It checks the status of both players. If one player survives, then we end the game (see Line 177).

Lines 179-196 define the _`draw()`_ function. It updates all of the graphics on the screen, for each new round.

On Lines 198-205, _`states = {}`_ declares a collection of states, or different screens that are needed for the game. This is also called a state machine, which provides the overall structure for the game logic. That includes any different modes or screens. It's a logical structure for your game code, where you don't need to put all your code into a loop to run the game.

Line 199 enters the _`TitleScreen()`_ into the state machine, which is the screen you see when you start the game. Line 200 adds in _`GetNameScreen()`_, which is the screen where you enter in the names of the two players. Line 201 adds in the _`CoinFlipScreen()`_, which is where you flip a coin to see who goes first.

**NEW CODE:** On Line 202, the code comment says, "_`#TODO: Add a second argument (boolean True) to the ChooseHandScreen parameters`_". You're going to update the code on Line 203. See the next section, "Write Your Own Code," for some guidance.

Currently, Line 203 adds in _`ChooseHandScreen(DECK)`_, which is where you pick the card that you want to start with. Line 204 adds in PlayScreen(), which is the main game screen. And, finally, Line 205 adds in VictoryScreen(), which is the screen you go to when the game is over.

Line 208 is _`game = GameRunner(SCREEN, states, "Title")`_. It's the line that actually starts the game runner. Everything up to this line was all the setup, but the code starts running with this line.

# Write Your Own Code

=======

# The Final Code

I included a solution file for Level 7, Challenge 2. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [IncrediCards Challenge 2 - Solution file](https://github.com/CodaKids/Python1/blob/IncrediCoders/Solutions/Level7/IncrediCards_Challenge2_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

## More Level 7 Resources

In addition to these Level 7 challenges, we also have the Help page for the book, Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 7: Help](https://github.com/CodaKids/Python1/wiki/Level-7:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 7: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-7:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about the lessons we covered in Level 7. 

* **[Level 7: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-7:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 7: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-7:-Unplugged-Activity)** - In this game, we recreate the basic aspects of the IncrediCards game, but in real life! 

* **[Level 7: Rewards](https://github.com/CodaKids/Python1/wiki/Level-7:-Rewards)** - If you completed the IncrediCards project that we talked about in our text messages, then I set up this page to act as a reward. You can see some illustrations of how the art of the card game was made!