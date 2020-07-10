Hello, class! This page is to help you, in case you get stuck with the instructions that I gave you during class. My class notes are in the book, so please refer to that first.

Let's start with some definitions so that you know what all the words mean, that I've been telling you during class:

1. **Variable**: A variable in Python is like a drawer in which you can put stuff and take or change the value later. For example, we put Annie's class introduction into the **text_annie_conda** variable.
2. **Import**: Importing files that give us our gaming functions at the beginning of the Python file is to set up the environment (for example, our font size, console size, and so on). In our **ClassIntorudctions_Solution.py** file, we import some code from the **init.py** file on Line 1, and on Line 2, we import **pygame** to get our gaming functions.
3. **Important variables**:
   * **current_character**: The person who is currently giving their introduction.
   * **current_text**: The introduction.
   * **event.type**: The keyboard event type, like pygame.QUIT and pygame.KEYDOWN. This tracks whether you're pressing the ESC key to quit the game or one of the number keys to select a classmate.
   * **event.key**: The keyboard event to select the classmate you want to talk. We first use this variable on Line 44. For example, if you press 1 on the keyboard, you select Annie Conda's introduction, and the 1 key gets captured into this variable.
4. **Select the different classmates**:
   * **event.key==pygame.K_1**: Choose Annie Conda by using the #1 key
   * **event.key==pygame.K_2**: Choose Bayo Wolf by using the #2 key
   * **event.key==pygame.K_3**: Choose Grafika Turtle by using the #3 key
