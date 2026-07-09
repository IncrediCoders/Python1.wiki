![Scratcher_PointSide](https://user-images.githubusercontent.com/127263132/232710172-2d36f5a6-38f1-4194-924a-9392e6929800.png)

_**Mrs. Scratcher** added this page on March 14, 2025_

<br/>

Let's begin your first challenge for Level 2! 

You're going to add two more classmate introductions to your app. One is for the twins, RAM & ROM, and one is for Amphib Ian. That will be a total of 14 introductions (you previously had 12). 

We're going to add the keyboard keys "E" and "R."

To find the Level 2 Challenge 1 code template, open the **Level 2** folder, the **Challenges** folder, and then the **Challenge 1** folder. You should already have the files downloaded onto your computer (see [Load the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files)). Open the [ClassIntroductionsChallenge1.py](https://github.com/CodaKids/Python1/blob/master/Level2/Challenges/ClassIntroductionsChallenge1/ClassIntroductionsChallenge1.py) file in Visual Studio Code to build the program by following along with my instructions below!

I broke these instructions down into a few sections:
* [Explaining the Code: Load the Images](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#explaining-the-code-load-the-images)
* [Write the Code: Add New Images](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#write-the-code-add-new-images)
* [Explaining the Code: Set the Introduction Text](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#explaining-the-code-set-the-introduction-text)
* [Uncomment the Code: Add More Introduction Text](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#uncomment-the-code-add-more-introduction-text)
* [Explaining the Code: Set the Key Events](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#explaining-the-code-set-the-key-events)
* [Copy the Code: Add RAM & ROM](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#copy-the-code-add-ram--rom)
* [Write Your Own Code: Add Amphib Ian](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-1#write-your-own-code-add-amphib-ian)

# Explaining the Code: Load the Images

On Line 1, you'll find the code _`from init import * #Gives us many helpful functions`_. Like in Level 1, it initializes the functions that will be used throughout this project. (That's why we call it the _init_ file.) It imports _`pygame`_ and a lot of other functions, including bringing in our image files, displaying text, setting up our font, and setting the size and placement of our images.

On Line 3, _`#Loads the background and images`_, this is a comment, as it has a "#" before the text, which means it is describing what will happen in the next lines: Lines 4-16 load the background and the classmates' images.

On Line 4, _`background = load_file("Assets/Background.png")`_, loads the background picture into the project. This way you can see my classroom in your window.

On Line 5, _`annie_conda = load_file("Assets/AnnieConda.png")`_, loads the picture of your classmate Annie Conda into the project.

On Line 6, _`bayo_wolf = load_file("Assets/BayoWolf.png")`_, loads the picture of your classmate Bayo Wolf into the project.

On Line 7, _`grafika_turtle = load_file("Assets/GrafikaTurtle.png")`_, loads the picture of your classmate Grafika Turtle into the project.

On Line 8, _`intelli_scents = load_file("Assets/IntelliScents.png")`_, loads the picture of your classmate Intelli Scents into the project.

On Line 9, _`java_lynn = load_file("Assets/JavaLynn.png")`_, loads the picture of your classmate Java Lynn into the project.

On Line 10, _`captain_javo = load_file("Assets/CaptainJavo.png")`_, loads the picture of your classmate Captain Javo into the project.

On Line 11, _`jitter_bug = load_file("Assets/JitterBug.png")`_, loads the picture of your classmate Jitter Bug into the project.

On Line 12, _`paul_python = load_file("Assets/PaulPython.png")`_, loads the picture of your classmate Paul Python into the project.

On Line 13, _`quackintosh = load_file("Assets/Quackintosh.png")`_, loads the picture of your classmate Quackintosh into the project.

On Line 14, _`sb_turtle = load_file("Assets/SBTurtle.png")`_, loads the picture of your classmate SB Turtle into the project.

On Line 15, _`sidewinder = load_file("Assets/SideWinder.png")`_, loads the picture of your classmate SideWinder into the project.

On Line 16, _`syntax_turtle = load_file("Assets/SyntaxTurtle.png")`_, loads the picture of your classmate Syntax Turtle into the project.

# Write Your Own Code: Add New Images

The first code that you're going to write is after Line 17.

The code comment on Line 17, _`#TODO: Add the images for RAM & ROM and Amphib Ian here`_, directs you to add the images (like the previous lines) for RAM and ROM and Amphib Ian.

On Line 18, **_copy the following code_**:

> ```python
> ram_rom = load_file("Assets/RAMROM.png")
>```

That loaded in the RAM & ROM image. (They presented to our class together.)

On Line 19, _**type in**_ _`amphib_ian`_ on the line. That's the variable that you'll use to load in Amphib Ian's image. **_Press the Spacebar_**, and then **_type the equals symbol_** (_`=`_). **_Add another space_**, and then **_type in the_** _`load_file()`_ **_function_**. Next, **_type in the image path_**, _`"Assets/AmphibIan.png"`_ inside the parentheses. Make sure the path is in quotes and there's a closing parenthesis after the end quote!

# Explaining the Code: Set the Introduction Text

On Line 21, you'll see the comment, _`#Stores the character text into the variables`_. The "#" symbol, before the text, means that the line of code won't run (it's a comment). This comment explains that the next section of code (Lines 22-36) will store the character text into the variables. We call this _setting_ the variables.

On Line 22, you'll find the code, _`text_annie_conda  = "Hello! I'm Annie Conda. \nI come from Sanfran-Hissco, Cowlifornia. I've done a little coding. My favorite musician is
Justin Timbersnake. I'm also partial to Hissy Elliott. My favorite Pigxar movie is Rattle-toulle. I love to make trivia games and word games."`_. This code stores the character text of Annie Conda into the variable for Annie Conda's introduction (_`text_annie_conda`_).

On Line 23, you'll find the code, _`text_bayo_wolf  = "I'm Bayo Wolf, from Little Squawk, Barkansas. I'm the best at SpaceWars and great at Mega Mechs in my Grendel mech. My favorite movies are The Dogfather, Jurassic Bark, Citizen Canine, and Stall Wars: The Empire Strikes Cats. My top actors are Brad Pitbull, Howly Berry, and Sandra Bulldog. "`_. It stores the character text of Bayo Wolf into his text variable.

On Line 24, you'll find the code, _`text_grafika_turtle  = "My name is Grafika Turtle. I live here, in Red-mutt, Washeepton. Now I get to go to school with my best friend. Hi, Paul! I love the movie Wizard of Paws, and my favorite artist is Pablo Pigcasso. I like coding in Turtle Graphics, and my brother Syntax and I are pretty good at coding card games. "`_. It stores the character text of Grafika Turtle into her text variable.

On Line 25, you'll find the code, _`text_intelli_scents  = "Hi. I'm Intelli-Scents from Minnea-pawlis, Minnow-soda. My top movies are Hack to the Future, Mission Impawsible with Eat'n Hunt, and Hair-Spay. My top artist is Vincent van Gopher, top book is The Time Machine by H.G. Gills, and my favorite neurologist is Digmund Freud."`_. It stores the character text of Intelli-Scents into her text variable.

On Line 26, you'll find the code, _`text_java_lynn  = "I'm Java Lynn, also from Minnea-pawlis. I shop at Blooming Tails and read Vanity Fur. Top movies are Hairy Otter 8, Catsaway with Tomcat Hanks, and the Sound of Mew-sic. My actors are Bill Furry and Scarlett Johamster. I love the art \"Squirrel with the Acorn Earrings.\" "`_. It stores the character text of Java Lynn into her text variable.

On Line 27, you'll find the code, _`text_captain_javo  = "I'm Captain Javo, from Indiana-pawlis, Fin-diana. The movies I like are The Fast and Furry-us, Paws, and Clawshank Redemption. My actors are Woodchuck Norris, Billy Grrr-ystal, and Will Ferret. My musicians are Kitty Purry and Britney Ears. My favorite programming language is Java. "`_. It stores the character text of Captain Javo into his text variable.

On Line 28, you'll find the code, _`text_jitter_bug  = "I am Jitter Bug, from Ant-aheim, Cowlifornia. My favorite movies are Mrs. Doubtspider and Twi-mite. I love the Stall Wars character Luke Flywalker. My top actors are Kristin Ear-Wiig and Molly Ringworm. My favorite musicians are Beeyonce, Flyley Flyrus, and Nine-Inch Snails. "`_, stores the character text of Jitter Bug into the variable for Jitter Bug's character image.

On Line 29, you'll find the code, _`text_paul_python  = "Hi. I'm Paul Python. My home is just over the bridge in Sea-cattle. Mega Mechs is my favorite game, and the reason why I'm here, by winning the tournament! I love the actor David Hisselhoff, and I agree with Annie that Justin Timbersnake makes awesome music! But I also like White Snake. "`_, stores the character text of Paul Python into the variable for Paul Python's character image.

On Line 30, you'll find the code, _`text_quackintosh = "Hello. I'm Quackintosh, from nearby Bill-view, Washeepton. My top actors are Audrey Honkburn, Goose Willis, Squawkin Phoenix, Robird De Niro, Hennifer Lawrence, and Woody Owlen. My musicians are Swan Bon Jovi, Michael Quackson, and Ozzy Ostrich. My top art is \"Son of Duck.\" "`_, stores the character text of Quackintosh into the variable for Quackintosh's character image.

On Line 31, you'll find the code, _`text_sb_turtle = "Hey. I'm SB Turtle, from New-ark, Moo Jersey. My top actresses are Shelly Long and Zooey Deshell. I'm a founding member of the Shell Scouts, and my favorite programming language is Microsoft Small Basic. Oh, and I grow into a giant monster, but that's for a different book. "`_

On Line 32, you'll find the code, _`text_sidewinder = "I'm SideWinder, from Salt-Snake City, Mewtah. I'm the best at SpaceWars, despite what Bayo thinks. My favorite movie is Snakes on a Glider, my favorite actor is Sylvester Stallion, and my favorite musician is Nine-Inch Snails. Jitter Bug has good taste. "`_, stores the character text of Side Winder into the variable for Side Winder's character image.

On Line 33, you'll find the code, _`text_syntax_turtle = "What's up? Syntax Turtle in the house. I'm from here, Red-Mutt, with my twin sis Grafika. My favorite actress is Natalie Porkman, and my favorite artist is Lizardnardo Da Vinci. My top games are \"Skate and Fly\" and Porkymon, and I'm looking forward to making a Codu Kids card game! "`_, stores the character text of Syntax Turtle into the variable for Syntax Turtle's character image.

# Uncomment the Code: Add More Introduction Text

On Line 34, you'll find the comment, _`#TODO: Uncomment the introduction for RAM & ROM and Amphib Ian below`_. After you uncomment Lines 35 and 36, they will run as code just like the text in Line 33.

On Line 35, you'll find the code, _`#text_ram_rom = "Heya! We're RAM and ROM. We came from the other side of the country, Woolshington DC. We like Meryl Sheep, Dustin Hoofman, and Eva Longhornia. Our favorite musician is Lady Baa-Baa, and our sensei is the Dali Llama. We're working on a top-secret project! "`_ **_Delete the hash tag at the beginning of this line_**, to uncomment this line of code. This line stores the text into the _`text_ram-rom`_ variable. You'll use this variable later, to show the text on the screen.

On Line 36, you'll find the code, _`#text_amphib_ian  = "Yo, yo. What's hopping, peeps? Name's Amphib Ian. My launchpad is Croaklahoma City. My choice singer is Demi Lovatoad. And my fave artwork is \"Mourning Son\" by Edwart Hopper. My go-to game to code is Froggy Road. That's it. I'll catch you on the flip flop! "`_. **_Remove the hash tag at the beginning of this line of code as well_**. This is the second line you need to uncomment. This is the text that is said by Amphib Ian.

# Explaining the Code: Set the Key Events

On Line 38, you see a comment _`#Assigns our character and text variables`_, that tells you what the next lines will do which is set variable names to each of the characters. 

On Line 39, _`current_character = annie_conda`_ sets the variable _`current_character`_ to the character Annie Conda.

On Line 40, _`current_text = text_annie_conda`_ sets the variable _`current_character`_ to the text of the character Annie Conda.

On Line 42, _`while running:`_, starts the while loop that will repeat the text a total of five times.

> ### While Loop
>   
> A _`while`_ loop is a type of loop that executes the block of code beneath it while the condition in the parentheses is true. In our case here, the condition is that we are still running the game. We initially set _`running = True`_, then change that condition to _`False`_ when we want the loop to end.

On Line 43, you can see _`display(background, current_text, current_character)`_, that is a function call. If you look at the _**inti.py**_ file, you will see this function on line 45. This function displays the current text and the current character on the background image that was loaded in earlier.

On Line 44, _`EVENTS = pygame.event.get()`_ sets the variable "EVENTS" to the pygame.event that was downloaded earlier.

> ### Event
>   
> An _event_ is an action done by the player. These can be keyboard presses, mouse clicks, or even movement of the mouse.

On Line 45, _`for event in EVENTS:`_ is a nested loop inside of the while loop that will run when there is an event in the "EVENTS" variable. 

A nested loop is when you have a loop (such as a _`for`_ loop) inside of another loop. Each time the outer loop runs, then the inner loop starts over and runs however many times it is set for.

On Line 46, the if statement _`if event.type == pygame.QUIT:`_, will evaluate to true or false. When the condition is false, then the code will skip on Line 47 and move to Line 48. Otherwise Line 47 will run.

> ### If Ladder/Statement
>   
> An _`if`_ ladder is a sequence of conditional _`if`_ statements that execute if the condition is true. These if statements check to see if the player has pressed the 'x' button to end the game and close the window.

On Line 47, as mentioned _`running = False`_ runs when the _`event.type == pygame.QUIT`_ condition is true. The _`running = False`_ will store false value in the "running" variable.

On Line 48, _`if event.type == pygame.KEYDOWN:`_, this is another evaluation of true or false whether the variable _`event.type`_ is equal to a certain command from the pygame file which in this case is KEYDOWN.

On Line 49, _`if event.key == pygame.K_1:`_, this evaluation of true or false (and all following code on Lines 49 to 84) assuming that Line 48 was true, and then after this line, there will be more commands of what each of these loops create or assign. It is said that all code on Line 49 to 84 are inside the _`if event.type == pygame.KEYDOWN:`_ block. The if condition _`event.key == pygame.K_1`_ is true when you pressed key 1 on the keyboard.

On Line 50, _`current_character = annie_conda`_, if Line 49 is true, then the variable _`current_character`_ will be set to be the character of Annie Conda, and if Line 49 is false, it will move on to the next if statement on Line 52.

On Line 51, _`current_text = text_annie_conda`_, if Line 49 is true, after running Line 50 and set the _`current_character`_, then the variable "current_text" will be set to the text from Annie Conda.

On Line 52, _`if event.key == pygame.K_2:`_, this is another if statement that checks whether key 2 is pressed or not. If this condition is true, then code on Line 53 and 54 will run, otherwise will move on to Line 55.

On Line 53, _`current_character = bayo_wolf`_, if Line 52 is true, then the variable _`current_character`_ will be set to be the character of Bayo Wolf, and if Line 49 is false, it will move on to the next if statement on Line 55.

On Line 54, _`current_text = text_bayo_wolf`_, if Line 52 is true, then the variable _`current_text`_ will be set to the text from Annie Conda.

On Line 55, _`if event.key == pygame.K_3:`_, this is another if statement that checks whether key 3 is pressed or not. If this condition is true, then code on Line 56 and 57 will run, otherwise will move on to Line 58.

On Line 56, _`current_character = grafika_turtle`_, if Line 55 is true, then the variable _`current_character`_ will be set to be the character of Grafika Turtle, and if Line 55 is false, it will move on to the next if statement on Line 58.

On Line 57, _`current_text = text_grafika_turtle`_, if Line 55 is true, then the variable _`current_text`_ will be set to the text from Grafika Turtle.

On Line 58, _`if event.key == pygame.K_4:`_, this is another if statement that checks whether key 4 is pressed or not. If this condition is true, then code on Line 59 and 60 will run, otherwise the program will move on to Line 61.

On Line 59, _`current_character = intelli_scents`_, if Line 58 is true, then the variable _`current_character`_ will be set to be the character of Intelli Scents, and if Line 58 is false, it will move on to the next if statement on Line 61.

On Line 60, _`current_text = text_intelli_scents`_, if Line 58 is true, then the variable _`current_text`_ will be set to the text from Intelli Scents.

On Line 61, _`if event.key == pygame.K_5:`_, this is another if statement that checks whether key 5 is pressed or not. If this condition is true, then code on Line 62 and 63 will run, otherwise the program will move on to Line 64.

On Line 62, _`current_character = java_lynn`_, if Line 61 is true, then the variable _`current_character`_ will be set to be the character of Java Lynn, and if Line 61 is false, it will move on to the next if statement on Line 64.

On Line 63, _`current_text = text_java_lynn `_, if Line 61 is true, then the variable _`current_text_` will be set to the text from Java Lynn.

On Line 64, _`if event.key == pygame.K_6:`_, this is another if statement that checks whether key 6 is pressed or not. If this condition is true, then code on Line 65 and 66 will run, otherwise the program will move on to Line 67.

On Line 65, _`current_character = captain_javo`_, if Line 64 is true, then the variable _`current_character`_ will be set to be the character of Captain Javo, and if Line 64 is false, it will move on to the next if statement on Line 67.

On Line 66, _`current_text = text_captain_javo`_, if Line 64 is true, then the variable _`current_text`_ will be set to the text from Captain Javo.

On Line 67, _`if event.key == pygame.K_7:`_, this is another if statement that checks whether key 7 is pressed or not. If this condition is true, then code on Line 68 and 69 will run, otherwise the program will move on to Line 70.

On Line 68, _`current_character = jitter_bug`_, if Line 67 is true, then the variable _`current_character`_ will be set to be the character of Jitter Bug, and if Line 67 is false, it will move on to the next if statement on Line 70.

On Line 69, _`current_text = text_jitter_bug`_, if Line 67 is true, then the variable _`current_text`_ will be set to the text from Jitter Bug.

On Line 70, _`if event.key == pygame.K_8:`_, this is another if statement that checks whether key 8 is pressed or not. If this condition is true, then code on Line 62 and 63 will run, otherwise the program will move on to Line 64.

On Line 71, _`current_character = paul_python`_, if Line 70 is true, then the variable _`current_character`_ will be set to be the character of Paul Python, and if Line 70 is false, it will move on to the next if statement on Line 73.

On Line 72, _`current_text = text_paul_python`_, if Line 70 is true, then the variable _`current_text`_ will be set to the text from Paul Python.

On Line 73, _`if event.key == pygame.K_9:`_, this is another if statement that checks whether key 9 is pressed or not. If this condition is true, then code on Line 74 and 75 will run, otherwise the program will move on to Line 76.

On Line 74, _`current_character = quackintosh`_, if Line 73 is true, then the variable _`current_character`_ will be set to be the character of Quackintosh, and if Line 73 is false, it will move on to the next if statement on Line 76.

On Line 75, _`current_text = text_quackintosh`_, if Line 73 is true, then the variable _`current_text`_ will be set to the text from Quackintosh.

On Line 76, _`if event.key == pygame.K_0:`_, this is another if statement that checks whether key 0 is pressed or not. If this condition is true, then code on Line 77 and 78 will run, otherwise the program will move on to Line 79.

On Line 77, _`current_character = sb_turtle`_, if Line 76 is true, then the variable "current_character" will be set to be the character of SB Turtle, and if Line 76 is false, it will move on to the next loop statement on Line 79.

On Line 78, _`current_text = text_sb_turtle`_, if Line 76 is true, then the variable "current_text" will be set to the text from SB Turtle.

On Line 79, _`if event.key == pygame.K_q:`_, this is another if statement that checks whether key q is pressed or not. If this condition is true, then code on Line 80 and 81 will run, otherwise the program will move on to Line 82.

On Line 80, _`current_character = sidewinder`_, if Line 79 is true, then the variable _`current_character`_ will be set to be the character of Side Winder, and if Line 79 is false, it will move on to the next if statement on Line 82.

On Line 81, _`current_text = text_sidewinder`_, if Line 79 is true, then the variable _`current_text`_ will be set to the text from Side Winder.

On Line 82, _`if event.key == pygame.K_w:`_, this is another if statement that checks whether key w is pressed or not. If this condition is true, then code on Line 83 and 84 will run, otherwise the program will move on to Line 85.

On Line 83, _`current_character = syntax_turtle`_, if Line 82 is true, program will move to this line and set the variable _`current_character`_ to be the character of Syntax Turtle. If Line 82 is false, it will move on to the next statement after the if block, on Line 85, which is a comment that tells what you will make yourself.

On Line 84, _`current_text = text_syntax_turtle`_, if Line 82 is true, then the variable _`current_text`_ will be set to the text from Syntax Turtle.

# Write Your Own Code: Add RAM & ROM

On Line 85, you'll find the code comment, _`#TODO: Add the if statements for RAM & ROM and Amphib Ian here`_. As the comment says, on the next three lines (Lines 86-88), you'll need to assign RAM & ROM as the current character (they're together on the same screen), and to set the _`current_text`_ variable to hold their class introduction text.

On Line 86, _**write**_ _`if`_ first. The _`if`_ statement checks whether or not the user presses the E key. Pygame uses _`K_e`_ to represent the E key. These key names are Pygame constants. Look back to see how we wrote the code for the other characters. For example, take a look at Line 82, for Syntax Turtle's _`if`_ statement. Your code should look the same as Line 82, except the key is written as _`K_e`_ instead, for the E key.

On Line 87, you're going to set the current character's _`current_character`_ variable to the new character that you're adding in, which in this case is RAM and ROM (they are doing their presentation together). This line of code sets the image of RAM and ROM, to display on the background. You'll use the variable, _`ram_rom`_, which is where we stored their image. For an example of how to write this line of code, see Line 83, where you had set Syntax Turtle as the current character.

Here are the instructions for writing Line 87:
1. Make sure your cursor is indented. You should be at the same indentation level as Line 83. So, you currently should be indented to the right of the _`if`_ statement on Line 86.
2. **_Type in the_** _`current_character`_ **_variable_**.
3. **_Add a space and an equal sign_** (_`=`_).
4. **_Add another space_**, and then **_type in the_** _`ram_rom`_ **_variable_**.

On Line 88, _**type in the**_ _`current_text`_ _**variable**_, which contains the text for the featured character. You're going to change this variable to change the text for the character that you are adding in, which is RAM and ROM. This displays the text from RAM and ROM's class introduction, on the background. 

**_Add a space_**, **_an equal sign_** (_`=`_), **_and another space_**. Then write in the _`text_ram_rom`_ variable. This variable is where we stored the string of text for RAM and ROM. For an example of how to write this line of code, see Line 84, where you had set Syntax Turtle's class intro text as the current text.

# Write Your Own Code: Add Amphib Ian

On Line 89, _**write an**_ _`if`_ _**statement to add Amphib Ian to your program**_. Look back to see how we wrote it out for the other characters (Lines 49-84) and how you wrote it for RAM and ROM (Lines 86-88). Decide what you need to change. For example, you just wrote the _`if`_ statement (for RAM and ROM) on Line 86. Pygame uses the keyword _`K_r`_ to represent the R key. In other words, copy Line 86 here as well. Change the key name to _`K_r`_ instead of _`K_e`_.

On Line 90, **_set the variable of the character_** to the character that you are adding, which is Amphib Ian, in this case. This is the same process that you did for adding in RAM and ROM on Line 87. You can copy Line 87 and use Amphib Ian's _`amphib_ian`_ variable instead. Line 90 should be indented at the same level as Lines 83-84 and 87-88. The final Line of code is: _`current_character = amphib_ian`_

On Line 91, **_set the variable of the text to the character that you are adding_**, which is Amphib Ian still. You can copy Line 88 and replace _`text_ram_rom`_ with _`amphib_ian`_ instead. Make sure this line is indented at the same level as Line 90.

And then Line 92 is already written: _`pygame.quit()`_ It ends the game.

You did it! You created the 14 class introductions!

# The Final Code

I included a solution file for Level 2, Challenge 1. This file has all the code filled in, so if you run into any issues with your code (for example, if it doesn't compile/run, or if something isn't working correctly in your program), then you can take a look at the final code file to see what you did differently:

* [Class Introductions Challenge 1 - Solution file](https://github.com/CodaKids/Python1/blob/master/Solutions/Level2/ClassIntroductionsChallenge1_Solution.py)

> **IMPORTANT:** Please don't cheat yourself! Finish the game first!

# Next Steps

## Take the Next Challenge!

Next, you can take on Level 2, Challenge 2! This is a challenge where you do not use an if/else ladder, and instead put text and images into a Python list.

* [Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-2:-Challenge-2) 

## More Level 2 Resources

In addition to this Help page and the instructions for our Level 2 challenges, we also have Online Articles, a Learning Quiz, an Unplugged Activity, and a Rewards article:

* **[Level 2: Help](https://github.com/CodaKids/Python1/wiki/Level-2:-Help)** - This page helps you complete the instructions in the book, in case you get stuck.

* **[Level 2: Online Articles](https://github.com/CodaKids/Python1/wiki/Level-2:-Online-Articles)** - I made you a list of different web pages I found, which will help you learn more about creating Class Introudctions. 

* **[Level 2: Learning Quiz](https://github.com/CodaKids/Python1/wiki/Level-2:-Learning-Quiz)** - I wrote some questions in case you want to quiz yourself about what you learned. Or you can teach others and quiz them!

* **[Level 2: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-2:-Unplugged-Activity)** - I wrote this page with more details than what you saw in the book. In this game, you'll have one person act as the developer, and one person act as the variable where the developer choose a noun for the variable to say in the story that they tell!

* **[Level 2: Rewards](https://github.com/CodaKids/Python1/wiki/Level-2:-Rewards)** - If you have completed the Class Introductions project that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the Apple Award digital download, to show off your accomplishment!

## Level 3

After you're completely done with Level 2 (did you do the challenges?), then it's time to move on to Level 3! While you read through Level 3 in your book, you can check out the resources from Mrs. Codala, as she teaches you how to build the Classroom Quiz program:

* [Level 3: Classroom Quiz: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-3:-Classroom-Quiz:-All-Online-Resources)

I hope you had fun learning about class introductions! This is something that is very important for all of the future levels! Enjoy!

-- Mrs. Scratcher
