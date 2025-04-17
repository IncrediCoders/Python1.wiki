
![Intelli_Avatar_9](https://github.com/CodaKids/Python1/assets/127263132/8ec268b7-0e5c-4d61-b4c3-d6834eebd7ca)

_**Intelli-Scents** added this page on March 14, 2023_

<br/>

It's time for an extra challenge. This time you're going to create your own level designs! 

To start this bonus challenge, open your completed Level 5 code and build your own levels by following along with my instructions below!

# Creating Your Own Levels
In the assets folder of level 5, you’ll find the file “LevelCustom.txt”. This is going to be your template for building a level where you choose the obstacles.

First, we’ll need to change line 108 of the CreeperChase_Solution.py file.
Currently it says:
Manager.run(SCREEN, WINDOW, BLUE, "MAIN")

We need to replace the “MAIN” with “BONUS” so that it looks like this:
Manager.run(SCREEN, WINDOW, BLUE, "BONUS")

(Keep in mind we will have to change BONUS to MAIN if we want to play the original level in the future)

Now run the game, the level should look like this:

<img src="https://github.com/IncrediCoders/Python1/blob/IncrediCoders/Wiki%20Assets/Level_5/Level_5_Rewards/template.png" alt="template" width="1000"/>


Folder setup:
1. First, copy the **Assets** folder and rename it **Assets1**. This will save all the original level designs in the **Assets 1** folder (in case you need to switch back to use those levels). 
2. In your new **Assets** folder (named **Assets**), open **Level1.txt**. You will see a file that includes 0's, 1's, 2's, two 3's and one 4. Each of these numbers represents a different part of a level: 
    * **0**: The 0's are the air tiles (open space where the player can run, jump, or fly).
    * **1**: The 1's are the ground tiles (regular tiles to run on).
    * **2**: The 2's are the pain tiles (that kill or cause damage to the player).
    * **3**: The 3's are the exit portals (you need two 3 tiles).
    * **4**: The 4 is the entrance portal (you need just one 4 tile).

You will use these numbers to design your own custom level:
1. Delete numbers in the original file and replace them with the numbers (tiles) of your choosing. 
2. Make sure to save the file after you are done editing it. 
3. Test the level by playing the game. In videogame production, this is done by the developers and then is often done at scale by multiple people, in a process called Quality Assurance. As you play the game, take notes of all the changes you want to make. Return to Step 1 above, to refine your game level(s).

**Special Note:** In order to create the exit portal, there must be two 3's stacked vertically. The entrance portal, on the other hand, only requires one 4 to create (put the 4 two or three tiles above the surface). Each level should only have one entrance portal and one exit portal.

If you want to create more than one custom level, open any of the other level text files and repeat the process.


# Next Steps

After you are finished creating your new text file, run the game to play your new level! 

Next, you can take on the other challenges to add a time limit and to add batteries (health) to the game! When you're done, you can move on to Level 6, the Boss Battle!

## Take the other Challenges!

**[Challenge 1](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-1):** In this challenge, you are going to write code that will add a time limit for 45 seconds for each stage of the game.

**[Challenge 2](https://github.com/CodaKids/Python1/wiki/Level-5:-Challenge-2):** In this challenge, you are going to add batteries to the game. Paul collects the batteries to regain his health.

## More Level 5 Resources

* **[Level 5: Unplugged Activity](https://github.com/CodaKids/Python1/wiki/Level-5:-Unplugged-Activity)** - In this activity, you're going to test out videogame and velocity while physically moving through an obstacle course!

* **[Level 5: Rewards](https://github.com/CodaKids/Python1/wiki/Level-5:-Rewards)** - If you completed the Creeper Chase program that we talked about, then I set up this page to act as a reward. You can see some illustrations of me and learn more about who I am! You'll also find the **WHAT **Award digital download, to show off your accomplishment!

* **[Level 5: Creeper Chase: All Online Articles](https://github.com/CodaKids/Python1/wiki/Level-5:-Creeper-Chase:-All-Online-Resources)** - Return back to the main Level 5 page, with all our online resources!

## Level 6

After you're completely done with Level 5 (did you do the challenges?), then it's time to move on to Level 6! While you read through Level 6 in your book, you can check out the resources from Paul Python, as he teaches you how to build the Boss Battle program:

* [Level 6: Boss Battle - All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-6:-Boss-Battle:-All-Online-Resources)

I hope you had fun learning about the Creeper Chase game!

-- Intelli-Scents