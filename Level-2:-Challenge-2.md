![Scratcher_PenThink](https://user-images.githubusercontent.com/127263132/232709645-b97defe8-3e89-411d-937e-a412edd55643.png)

_**Mrs. Scratcher** added this page on March 14, 2025_

<br/>

Let's begin your second challenge for Level 2!

In this challenge, instead of using an if/else ladder, you'll put the text and images into a Python list!

To find the Level 2 Challenge 2 code template, open the **Level 2** folder, the **Challenges** folder, and then the **Challenge 2** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassIntroductionsChallenge2.py](https://github.com/CodaKids/Python1/blob/master/Level2/Challenges/ClassIntroductionsChallenge2/ClassIntroductionsChallenge2.py) file in Visual Studio Code to build the program by following along with my instructions below!

# Explaining the Code

On Line 1, you'll see _`from init import *  #Gives us many helpful functions`_. Like in Level 1, this line of code initializes each of the functions that will be used throughout this project.

On Line 3, _`#Loads the background and images`_, this is a comment as it has a "#" before the text, which means it is describing what will happen in the next lines: Lines 4 loads the background image, and Lines 5-18 load the classmates' images.

On Line 4, _`background = load_file("Assets/Background.png")`_, loads the background picture into the _`background `_ variable. This way you can see the image of my classroom on your window as the background.

On Line 5, _`annie_conda = load_file("Assets/AnnieConda.png")`_, loads the picture of the character Annie Conda into the _`annie_conda `_ variable. This variable will be used later to display the Annie Conda image on the window.

On Line 6, _`bayo_wolf = load_file("Assets/BayoWolf.png")`_, loads the picture of the character Bayo Wolf into the _`bayo_wolf `_ variable. This variable will be used later to display the Bayo Wolf image on the window.

On Line 7, _`grafika_turtle = load_file("Assets/GrafikaTurtle.png")`_, loads the picture of the character Grafika Turtle into the _`grafika_turtle `_ variable. This variable will be used later to display the Grafika Turtle image on the window.

On Line 8, _`intelli_scents = load_file("Assets/IntelliScents.png")`_, loads the picture of the character Intelli Scents into the _`intelli_scents `_ variable. This variable will be used later to display the Intelli Scents image on the window.

On Line 9, _`java_lynn = load_file("Assets/JavaLynn.png")`_, loads the picture of the character Java Lynn into the _`java_lynn `_ variable. This variable will be used later to display the Java Lynn image on the window.

On Line 10, _`captain_javo = load_file("Assets/CaptainJavo.png")`_, loads the picture of the character Captain Javo into the _`captain_javo `_ variable. This variable will be used later to display the Captain Javo image on the window.

On Line 11, _`jitter_bug = load_file("Assets/JitterBug.png")`_, loads the picture of the character Jitter Bug into the _`jitter_bug `_ variable. This variable will be used later to display the Jitter Bug image on the window.

On Line 12, _`paul_python = load_file("Assets/PaulPython.png")`_, loads the picture of the character Paul Python into the _`paul_python `_ variable. This variable will be used later to display the Paul Python image on the window.

On Line 13, _`quackintosh = load_file("Assets/Quackintosh.png")`_, loads the picture of the character Quackintosh into the _`quackintosh `_ variable. This variable will be used later to display the Quackintosh image on the window.

On Line 14, _`sb_turtle = load_file("Assets/SBTurtle.png")`_, loads the picture of the character SB Turtle into the _`sb_turtle `_ variable. This variable will be used later to display the SB Turtle image on the window.

On Line 15, _`sidewinder = load_file("Assets/SideWinder.png")`_, loads the picture of the character Side Winder into the _`sidewinder `_ variable. This variable will be used later to display the Side Winder image on the window.

On Line 16, _`syntax_turtle = load_file("Assets/SyntaxTurtle.png")`_, loads the picture of the character Syntax Turtle into the _`syntax_turtle `_ variable. This variable will be used later to display the Syntax Turtle image on the window.

On Line 17, _` ram_rom = load_file("Assets/RAMROM.png")`_, loads the picture of the character RAM & ROM into the _`ram_rom `_ variable. This variable will be used later to display the RAM & ROM image on the window.

On Line 18, _`amphib_ian = load_file("Assets/AmphibIan.png")`_, loads the picture of the character Amphib Ian into the _`amphib_ian `_ variable. This variable will be used later to display the Amphib Ian image on the window.

On Line 20, _`#Stores the character text into the variables`_ you can see there is a "#" before the text, and as you remember this is a commented line. This comment describes what the next lines will do. As the comment tells, next lines (Line 21 to 34) will store the character texts into the variables.

On Line 21, _`text_annie_conda  = "Hello! I'm Annie Conda. \nI come from Sanfran-Hissco, Cowlifornia. I've done a little coding. My favorite musician is
Justin Timbersnake. I'm also partial to Hissy Elliott. My favorite Pigxar movie is Rattle-toulle. I love to make trivia games and word games."`_, stores the character text of Annie Conda into the _`text_annie_conda`_ variable to use with Annie Conda's character image.

On Line 22, _`text_bayo_wolf  = "I'm Bayo Wolf, from Little Squawk, Barkansas. I'm the best at SpaceWars and great at Mega Mechs in my Grendel mech. My favorite movies are The Dogfather, Jurassic Bark, Citizen Canine, and Stall Wars: The Empire Strikes Cats. My top actors are Brad Pitbull, Howly Berry, and Sandra Bulldog."`_, stores the character text of Bayo Wolf into the _`text_bayo_wolf `_ variable to use with Bayo Wolf's character image.

On Line 23, _`text_grafika_turtle  = "My name is Grafika Turtle. I live here, in Red-mutt, Washeepton. Now I get to go to school with my best friend. Hi, Paul! I love the movie Wizard of Paws, and my favorite artist is Pablo Pigcasso. I like coding in Turtle Graphics, and my brother Syntax and I are pretty good at coding card games."`_, stores the character text of Grafika Turtle into the _`text_grafika_turtle`_ variable to use with Grafika Turtle's character image.

On Line 24, _`text_intelli_scents  = "Hi. I'm Intelli-Scents from Minnea-pawlis, Minnow-soda. My top movies are Hack to the Future, Mission Impawsible with Eat'n Hunt, and Hair-Spay. My top artist is Vincent van Gopher, top book is The Time Machine by H.G. Gills, and my favorite neurologist is Digmund Freud."`_, stores the character text of Intelli Scents into the _`text_intelli_scents`_ variable to use with Intelli Scents' character image.

On Line 25, _`text_java_lynn  = "I'm Java Lynn, also from Minnea-pawlis. I shop at Blooming Tails and read Vanity Fur. Top movies are Hairy Otter 8, Catsaway with Tomcat Hanks, and the Sound of Mew-sic. My actors are Bill Furry and Scarlett Johamster. I love the art \"Squirrel with the Acorn Earrings.\" "`_, stores the character text of Java Lynn into the _`text_java_lynn `_ variable to use with Java Lynn's character image.

On Line 26, _`text_captain_javo  = "I'm Captain Javo, from Indiana-pawlis, Fin-diana. The movies I like are The Fast and Furry-us, Paws, and Clawshank Redemption. My actors are Woodchuck Norris, Billy Grrr-ystal, and Will Ferret. My musicians are Kitty Purry and Britney Ears. My favorite programming language is Java. "`_, stores the character text of Captain Javo into the _`text_captain_javo `_ variable to use with Captain Javo's character image.

On Line 27, _`text_jitter_bug  = "I am Jitter Bug, from Ant-aheim, Cowlifornia. My favorite movies are Mrs. Doubtspider and Twi-mite. I love the Stall Wars character Luke Flywalker. My top actors are Kristin Ear-Wiig and Molly Ringworm. My favorite musicians are Beeyonce, Flyley Flyrus, and Nine-Inch Snails. "`_, stores the character text of Jitter Bug into the _`text_jitter_bug `_ variable to use with Jitter Bug's character image.

On Line 28, _`text_paul_python  = "Hi. I'm Paul Python. My home is just over the bridge in Sea-cattle. Mega Mechs is my favorite game, and the reason why I'm here, by winning the tournament! I love the actor David Hisselhoff, and I agree with Annie that Justin Timbersnake makes awesome music! But I also like White Snake. "`_, stores the character text of Paul Python into the _`text_paul_python `_ variable to use with Paul Python's character image.

On Line 29, _`text_quackintosh = "Hello. I'm Quackintosh, from nearby Bill-view, Washeepton. My top actors are Audrey Honkburn, Goose Willis, Squawkin Phoenix, Robird De Niro, Hennifer Lawrence, and Woody Owlen. My musicians are Swan Bon Jovi, Michael Quackson, and Ozzy Ostrich. My top art is \"Son of Duck.\" "`_, stores the character text of Quackintosh into the _`text_quackintosh `_ variable to use with Quackintosh's character image.

On Line 30, _`text_sb_turtle = "Hey. I'm SB Turtle, from New-ark, Moo Jersey. My top actresses are Shelly Long and Zooey Deshell. I'm a founding member of the Shell Scouts, and my favorite programming language is Microsoft Small Basic. Oh, and I grow into a giant monster, but that's for a different book. "`_ stores the character text of SB Turtle into the _`text_sb_turtle `_ variable to use with SB Turtle's character image.

On Line 31, _`text_sidewinder = "I'm SideWinder, from Salt-Snake City, Mewtah. I'm the best at SpaceWars, despite what Bayo thinks. My favorite movie is Snakes on a Glider, my favorite actor is Sylvester Stallion, and my favorite musician is Nine-Inch Snails. Jitter Bug has good taste. "`_, stores the character text of Side Winder into the _`text_sidewinder `_ variable to use with Side Winder's character image.

On Line 32, _`text_syntax_turtle = "What's up? Syntax Turtle in the house. I'm from here, Red-Mutt, with my twin sis Grafika. My favorite actress is Natalie Porkman, and my favorite artist is Lizardnardo Da Vinci. My top games are \"Skate and Fly\" and Porkymon, and I'm looking forward to making a Codu Kids card game! "`_, stores the character text of Syntax Turtle into the _``text_syntax_turtle_ variable to use with Syntax Turtle's character image.

On Line 33, _`text_ram_rom = "Heya! We're RAM and ROM. We came from the other side of the country, Woolshington DC. We like Meryl Sheep, Dustin Hoofman, and Eva Longhornia. Our favorite musician is Lady Baa-Baa, and our sensei is the Dali Llama. We're working on a top-secret project! "`_, stores the character text of RAM and ROM into the _`text_ram_rom `_ variable to use with their character images.

On Line 34, _`text_amphib_ian  = "Yo, yo. What's hopping, peeps? Name's Amphib Ian. My launchpad is Croaklahoma City. My choice singer is Demi Lovatoad. And my fave artwork is \"Mourning Son\" by Edwart Hopper. My go-to game to code is Froggy Road. That's it. I'll catch you on the flip flop! "`_, stores the character text of Amphib Ian into the _`text_amphib_ian `_ variable to use with Amphib Ian's character image.

# Uncomment the Code

You're just going to uncomment (remove the hashtag) for Lines 40, 47, and 48.

On Line 37, the comment _`#Initializes the lists`_ explains that Lines 38 and 40 initialize the two list variables to contain the characters and their introduction text.

On Line 38, _`CHARACTERS = []`_ creates the list and assigns it to the _`CHARACTERS`_ variable.  

> ### List
>   
> A list is a data structure that stores a list of elements. Currently, the list is empty, but we'll add the characters' variables into this list. Lists have an index, where each item in the list is assigned a number, based on the order that they are entered into the list. The index starts with _`0`_, which corresponds with the first element in the list. Lists are often called arrays in other programming languages. Python is unique from some other languages, in that you can dynamically add more elements to the list, as you go. Often, arrays are a fixed length.

On Line 39, _`#TODO: Uncomment the line below to initialize the TEXT list`_ instructs you to uncomment the next line, Line 40, so that it will be included when you run the code.

On Line 40, **_uncomment_** the _`#TEXT = []`_ code. This line initializes the _`TEXT`_ list, for storing all the introduction text that was said by the characters. This list is also empty at this point.

On Line 42, the comment _`#Adds the characters and text to the lists`_ explains that Lines 43-44 add the characters and their text messages to the two lists.

On Line 43, the  code _`CHARACTERS.append(annie_conda)`_ adds the _`annie_conda`_  variable, which adds Annie Conda's image variable in the end of the _`CHARACTERS`_ list. The _`append()`_ function is used in Python for adding new items into the end of a list.

On Line 44, _`TEXT.append(text_annie_conda)`_ adds the text from Annie Conda's introduction, which is stored in the _`text_annie_conda`_ variable, to the end of the _`TEXT`_ list.

On Line 46, the comment _`#TODO: Uncomment the two lines below`_ instructs you to remove the hash tags on Lines 47-48, so that they are included when you run your code.

On Line 47, **_uncomment_** _`#CHARACTERS.append(bayo_wolf)`_ by removing the hash tag at the beginning of the line. After you uncomment this line, this code adds the character Bayo Wolf's image variable to the end of the _`CHARACTERS`_ list.

On Line 48, **_uncomment_** _`#TEXT.append(text_bayo_wolf)`_ to add Bayo Wolf's introduction text to the end of the **_TEXT_** list.

# Copy the Code: Add Grafika and Intelli-Scents

On Line 50, the comment _`#TODO: Add the rest of the characters to the lists`_ instructs you to add the rest of characters to the _`CHARACTERS`_ list and the introduction text messages to the _`TEXT`_ list, just like you did in Lines 43, 44, 47, and 48.

On Line 51, you'll need to add Grafika Turtle to the character list. **_Type in the following code_**: _`CHARACTERS.append(grafika_turtle)`_

On Line 52, you'll add Grafika Turtle's class introduction to the _`TEXT`_ list. You'll use the _`TEXT.append()`_ function from Line 48. The difference is that you'll include the _`text_grafika_turtle`_ variable to make sure it's Grafika's text that gets displayed on the background. **_Type in the code_**: _`TEXT.append(text_grafika_turtle)`_

On Line 53, you're going to add IntelliScents to the character list. This is similar to Lines 47 and 51. You'll use the _`CHARACTERS.append()`_ function, and you'll send the _`intelli_scents`_ image variable to the function. This will be used to show the IntelliScents background image on the screen. **_Type in the code_**: _`CHARACTERS.append(intelli_scents)`_

On Line 54, you'll add IntelliScents' class introduction to the text list. This is similar to Line 52, where you set up Grafika's text to display it on the screen. **_Type in the code_**: _`TEXT.append(text_intelli_scents)`_

# Write Your Own Code: Adding the Other Characters

On Line 55, you're going to add Java Lynn to the character list. This is like the code you wrote on Line 53, for IntelliScents' background image. _**Type in the**_ _`CHARACTERS.append()`_ _**function**_. Inside the parentheses, _**type in the**_ _`java_lynn`_ _**variable**_.

> ### Function
>   
> A function is a block of code that performs one or more specific action(s) For example if a variable's value is equal to 1, then a function for displaying its value would display the number 1. In this example, _`CHARACTERS.append()`_ includes the _`append()`_ method, which is a built-in function from Python's list library. A function is generally defined as a standalone block of code, while a method is a code that is class or object specific.

On Line 56, you'll add Java Lynn's class introduction to the text list. This is similar to the code you wrote on Line 54. _**Type in the**_ _`TEXT.append()`_ _**function**_. Inside the parentheses, _**type in the**_ _`text_java_lynn`_ _**variable**_. This sets up Java Lynn's introduction text to show on her background image.

On Line 57, you want to add Captain Javo to the character list. This is like the code you wrote on Lines 53 and 55. _**Type in the**_ _`CHARACTERS.append()`_ _**function**_. Inside the parentheses, _**type in the**_ _`captain_javo`_ _**variable**_.

On Line 58, you want to add Captain Javo's class introduction to the text list. This is similar to the code you wrote on Lines 54 and 56. _**Type in the**_ _`TEXT.append()`_ _**function**_. Inside the parentheses, _**type in the**_ _`text_captain_javo`_ _**variable**_.

On Line 59, you're going to add Jitter Bug to the character list. _**Use the same function that you did on Line 57**_. This time, _**type in the**_ _`jitter_bug`_ _**variable**_, which acts as the function's argument. This sets up the Jitter Bug background image to be displayed.

On Line 60, you're going to add Jitter Bug's class introduction to the text list. _**Use the same function that you did on Line 58**_ for Captain Javo. This time, _**type in the**_ _`text_jitter_bug`_ _**variable**_, which acts as the function's argument. This sets up the Jitter Bug introduction text to be displayed over her background image.

On Line 61, you'll add Paul Python to the character list. _**Use the same function that you did on Line 59**_. This time, _**type in the**_ _`paul_python`_ _**variable**_.

On Line 62, you'll add Paul Python's class introduction to the text list. _**Use the same function that you did on Line 60**_. This time, _**type in the**_ _`text_paul_python`_ _**variable**_.

On Line 63, you'll add Quackintosh to the character list. _**Copy Line 61**_ and _**use the**_ _`quackintosh`_ _**variable**_.

On Line 64, you'll add Quackintosh's class introduction to the text list. _**Copy Line 62**_ and _**use the**_ _`text_quackintosh`_ _**variable**_.

On Line 65, you'll add SB Turtle to the character list. _**Copy Line 63**_ and _**use the**_ _`sb_turtle`_ _**variable**_.

On Line 66, you'll add SB Turtle's class introduction to the text list. _**Copy Line 64**_ and _**use the**_ _`text_sb_turtle`_ _**variable**_. 

On Line 67, you'll add Sidewinder to the character list. _**Copy Line 65**_ and _**use the**_ _`sidewinder`_ _**variable**_.

On Line 68, you'll add Sidewinder's class introduction to the text list. _**Copy Line 66**_ and _**use the**_ _`text_sb_turtle`_ _**variable**_. 

On Line 69, you'll add Syntax Turtle to the character list. _**Copy Line 67**_ and _**use the**_ _`syntax_turtle`_ _**variable**_.

On Line 70, you'll add Syntax Turtle's class introduction to the text list. _**Copy Line 68**_ and _**use the**_ _`text_sytax_turtle`_ _**variable**_. 

On Line 71, you'll add RAM and ROM to the character list. _**Use the function from Line 69**_ and _**use the RAM and ROM image variable back from Line 17**_.

On Line 72, you'll add RAM and ROM's class introduction to the text list. _**Use the function from Line 70**_ and _**use the RAM and ROM text variable back from Line 33**_.

On Line 73, you'll add Amphib Ian to the character list. _**Use the function from Line 71**_ and _**use the Amphib Ian image variable back from Line 18**_.

On Line 74, you'll add Amphib Ian's class introduction to the text list. _**Use the function from Line 72**_ and _**use the Amphib Ian text variable back from Line 34**_.

# Explaining the Code: Set the Key Events

On Line 76, _`running = True`_ creates a new variable, _`running`_, and sets its value to _`True`_. This sets up the loop on Line 79 to always run, until the _`running`_ variable is set to _`False`_ instead (see Line 86).

On Line 77, _`#Starts at the first character in the list`_ is a comment that states that the _`while running`_ loop will start with the first character (the first item in the list).

On Line 78, _`index_number = 0`_ creates a new variable to keep track of where you're at in the list, and as the comment in Line 77 stated, it starts at the first character, which is the 0th item in the list.

On Line 79, _`while running:`_ starts the loop, and since you set the variable, _`running`_, to _`True`_, so it is basically saying "while true." Note that the _`while`_ loop statement always has a colon at the end of the line.

On Line 80, _`current_character = CHARACTERS[index_number]`_ sets the current character that you wrote out earlier equal to the current index or place in the character list.

On Line 81, _`current_text = TEXT[index_number]`_ sets the current text or class introduction that you wrote out earlier equal to the current index or place in the text list.

On Line 82, _`display(background, current_text, current_character)`_ displays the image of the current character while showing the character's introduction text on the background.

On Line 83, _`EVENTS = pygame.event.get()`_ calls the _`get`_ method of the _`pygame.event`_ library. This sets the EVENTS variable to include all the events from the player. This is in all our programs, because it gathers user input (such as keyboard and mouse activities).

On Line 84, _`for event in EVENTS:`_ creates a _`for`_ loop that loops through every event in our _`EVENTS`_ list, such as a key press or mouse click (on the exit **X**).

On Line 85, _`if event.type == pygame.QUIT:`_ will check to see if the player clicks the exit button.

On Line 86, _`running = False`_ sets the previously created _`running`_ variable to _`False`_. This exits you out of the _`while`_ loop, and the program ends. It closes the window.

On Line 87, you'll find _`if event.type == pygame.KEYDOWN: #Checks if the player presses a key`_. As the comment suggests, this line checks if the player pressed a key. If so, it runs the indented code below the _`if`_ statement (Lines 90-95). 

# Copy the Code: Switch Between Pages

Next, you're going to add an event for the Right key, in order to switch between pages.

On Line 89, you'll find the comment _`#TODO: Write two lines that check if the player presses the RIGHT key, to go to the next character`_. This is something that you're going to do, but keep the goal in mind of checking if the player presses the Right key (Line 90 checks this) and if so, your program displays the next character in the list (Line 91 does this by changing the value of the _`index_number`_ variable).

On Line 90, you're going to create the code for the first part of the "#TODO" comment on Line 89: you'll check if the player uses the Right key. Keep the same indentation level as the comment on Line 89. 

On Line 90, _**type the code**_: _`if event.key == pygame.K_RIGHT:`_

On Line 91, you'll complete the second part of the "#TODO" comment that's on Line 89: you'll update the _`index_number`_ variable to show the next character in the list. Remember to indent (tab) this line, so that it is indented to the right of Line 90. It should be the same indentation level as Line 86. 

On Line 91, _**type the code**_: _`index_number = index_number + 1`_
            
On Line 93, you should see the comment, _`#TODO: Write two lines that check if the player presses the LEFT key, to go to the previous character`_. You're going to check if the player presses the LEFT key (in Line 94) and if so, you're going to display the previous student/character (in Line 95).

On Line 94, you're going to check if the player presses the LEFT key. This line should be at the same indentation level as Line 90.

On Line 94, _**type the code**_: _`if event.key == pygame.K_LEFT:`_

On Line 95, you're going to display the previous character. Remember to indent (tab) this line, so you're one indentation level to the right of Line 94. You should be at the same indentation level as Line 91. The code is the same as Line 91, but you're going to subtract one number from the _`index_number`_ variable to move back to the previous character in the list. (On Line 91 you added one to the _`index_number`_ variable to show the next character in the list.)

On Line 95, _**type the code**_: _`index_number = index_number - 1`_

# Write Your Own Code: Cycle Through Introductions           

Next, on Lines 98-101, you're going to cycle through the list so that if you reach end of the list of characters, you start back over from the beginning of the list. And if the users press LEFT at the beginning of the list, then they cycle to the end of the list. For example, when the user gets to the last student in our list, Amphib Ian, and they press Right again, then they start the list over and cycle back to the first person, Annie. 

On Line 97, you'll see the comment, _`#If we reach the end of the list, we start from the beginning again`_. Line 98 is going to check if the user presses the Right key, after they got to the end of the list of students. If so, Line 99 sets the _`index_number`_ variable back to the first character in the list. Line 100 checks if the user presses the Left key when the first character is displayed. If so, Line 101 sets the _`index_number`_ variable to the last character in the list. Let's get to the code!

On Line 98, the line says _`if index_number == #TODO: Finish this if-statement to check if "index_number" equals the last character in the list`_. You're going to replace the _`#TODO`_ comment at the end of the if statement (after the _`==`_ symbol), with the number _`14`_. This checks if the user was displaying the last character, #13 (Amphib Ian), and then pressed the Right arrow key one more time, to increment the _`index_number`_ list to equal 14. 

On Line 98, after the _`==`_ symbol, **type** `_14:_` at the end of the line. Be sure to include a colon at the end of the _`if`_ statement.

On Line 99, you'll see the placeholder comment, _`#TODO: Add a statement to set "index_number" back to the first character in the list`_. In Python lists, the first value is stored in the "0" place. You're going to cycle the character list over, so that the user sees the first character again, at the beginning of the list. 

On Line 99, **set the _`index_number`_ variable to _`0`_**:
* **Type** _`index_number`_ at the beginning of the line.
* **Add a space**, and then **type the _`=`_ symbol**.
* **Add a space**, and then **type** _`0`_ at the end of the line.

Next, you'll add an _`if`_ statement that cycles from the first student (Annie) to the last one (Amphib Ian), when you press the Left arrow.

On Line 100, you'll see _`if index_number == #TODO: Finish this if-statement to check if "index_number" equals the first character in the list`_. Your goal is to finish this statement. You're going to replace the entire comment, at the end of the line, with _`-1:`_ instead. We are checking for the value _`-1`_, because this shows that the user pressed the Left arrow when displaying the first character, Annie, who is set to the 0 place in the _`index_number`_ list.

On Line 100, after the _`==`_ symbol, **type** `_-1:_` at the end of the line. Be sure to include a colon at the end of the _`if`_ statement.

On Line 101, you'll see the placeholder comment, _`#TODO: Add a statement to set "index_number" to the last character in the list`_. We're going to set the _`index_number`_ variable to _`13`_.

On Line 101, **set the _`index_number`_ variable to _`13`_**:
* **Type** _`index_number`_ at the beginning of the line.
* **Add a space**, and then **type the _`=`_ symbol**.
* **Add a space**, and then **type** _`13`_ at the end of the line.

On Line 103, _`pygame.quit()`_ ends the program and releases all the resources used to run the program.

Congratulations! You have completed the second challenge of Level 2!


## More Level 2 Resources

In addition to this Help page and the instructions for our Level 2 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 2: Help](https://github.com/CodaKids/Python1/wiki/Level-2:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 2: Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1)** - On this page, I show you how to add the instruction for RAM and ROM and one for Amphib Ian, totaling 14 class introductions.

* **[Level 2: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-2:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Class Introudctions. 

* **[Level 2: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-2:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 2: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-2:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer choose a noun for the variable to say in the story that they tell!

* **[Level 2: Rewards](https://github.com/CodaKids/Python1/wiki/Level-2:-Rewards)** - If you completed the Class Introductions project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment!

## Level 3

After you're completely done with Level 2 (did you do the challenges?), then it's time to move on to Level 3! While you read through Level 3 in your book, you can check out the resources from Mrs. Codala, as she teaches you how to build the Classroom Quiz program:

* [Level 3: Classroom Quiz: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-3:-Classroom-Quiz:-All-Online-Resources)