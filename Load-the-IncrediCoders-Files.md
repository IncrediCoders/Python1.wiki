<img src="https://github.com/CodaKids/Python1/blob/IncrediCoders/Wiki%20Assets/Level_1/Ch1_pg8_border_03_flipped_paul.png" alt="paul_ch1_avatar" width="200"/>

_**Paul Python** added this page on July 29, 2025_

<br/>

After you install Visual Studio Code (VSC), you'll need to load the IncrediCoders files into VSC. First, complete the steps at [Install Visual Studio Code, Python, and Pygame](https://github.com/CodaKids/Python1/wiki/IncrediCoders:-Install-Visual-Studio-Code,-Python,-and-Pygame).

All the files for IncrediCoders are on GitHub. It's free, and you don't need a GitHub account in order to download them. There are only two steps to get your IncrediCoders files into VSC:
1. [Download the IncrediCoders Files](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files#1-downloading-the-incredicoders-files)
2. [Open the IncrediCoders Files in VSC](https://github.com/CodaKids/Python1/wiki/Load-the-IncrediCoders-Files#2-opening-the-incredicoders-files-in-vsc)

We also provide two alternatives to load your files into Visual Studio Code:

* [Download GitHub Files Directly Through VSC](https://github.com/IncrediCoders/Python1/wiki/Load-the-IncrediCoders-Files#download-github-files-directly-through-vsc)
* [Clone a GitHub Repository Via Git Bash](https://github.com/IncrediCoders/Python1/wiki/Load-the-IncrediCoders-Files#clone-a-github-repository-via-git-bash)

**NOTE:** If you're logged into a GitHub account or are cloning the IncrediCoders GitHub repo, then you might see errors due to not being able to send Pull Requests back to the IncrediCoders GitHub repo. We don't have a working tree and only have one main branch to our repo, because we control the access to the code. You can't check out a working tree for our repo. 

## **1. Download the IncrediCoders Files**

1. Head to the main page of the [Python1 repository](https://github.com/CodaKids/Python1). 
2. Locate the green **Code** button (in the upper right) and click it. A drop down will appear. Click the **Download ZIP** option to download it. It will likely be downloaded into a default systems folder, such as your Downloads folder.
3. Once the file has been downloaded, extract it using your operating system's software. The name of the new, extracted folder will be *Python1-IncrediCoders*.

### To Open a Zipped File

You'll open the zipped file differently, depending on your operating system. 

**For Microsoft Windows computers:**
   1. Open File Explorer, and find the file.
   2. Right-click the zipped file, and either click **Extract Files** or **Open With** File Explorer (and then copy and paste the contents into a new folder).

**For Apple Mac computers:**
   1. Find the file in the Mac Finder window.
   2. Double click on the zipped file. It creates the new folder in the same directory.

**For Linux computers:**
   1. When you download the ZIP file, Linux asks you what application you want to use. You can use the default **Archive Manager**.
   2. Once the Archive Manager opens, click the **Extract** button in the upper left.

You are now ready to open the files in Visual Studio Code (VSC).

## **2. Opening the IncrediCoders Files in VSC**

1. Open up VSC. On the top left corner, select the **File** tab. A drop-down menu will appear. Click the **Open Folder...** option. 

   ![](https://github.com/IncrediCoders/Python1/blob/master/Wiki%20Assets/VSC/file_drop_down.png)

2. A file explorer window will appear. Navigate to the *Python1-IncrediCoders* folder and click **Select Folder**. 
![](https://github.com/IncrediCoders/Python1/blob/master/Wiki%20Assets/VSC/file_explorer.png)

**NOTE**: If you get a popup window that asks you if you trust the authors, click **Yes**. The reason likely is that the folder includes EXE files, which could potentially be harmful, if you open an EXE file from a non-trusted source.

Now, all the files should appear in VSC's Explorer pane. 

<img src=https://github.com/IncrediCoders/Python1/blob/master/Wiki%20Assets/VSC/vsc_explorer.png width=250>

Alternatively, you can drag and drop the folder into VSC (from a file explorer browser).

## Download GitHub Files Directly Through VSC

Visual Studio Code also allows you to download the GitHub files directly into the editor. You'll need to install [Git](https://git-scm.com/download), [create a GitHub account](https://docs.github.com/get-started/signing-up-for-github/signing-up-for-a-new-github-account) and install the [GitHub Pull Requests and Issues](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github) extension. Because there are a few steps to that, we instead included the process above, where you download the files and load them into Visual Studio Code. 

See more details about downloading GitHub files directly in VSC at [Working with GitHub in VS Code](https://code.visualstudio.com/docs/sourcecontrol/github). 

## Clone a GitHub Repository Via Git Bash

**Advantages for using Git Bash:**
* It works universally on all operating systems, including Mac and Linux.
* Once you’re comfortable with scripting (typing in the command lines), it’s very fast and easy to do.
* Using a command-line is another important skill to learn and get comfortable with!
* You can host your own repository (local on your computer, and online on GitHub or other Git websites).

**Cloning a Github repository via Git Bash:**

1. Download Git Bash from this URL (make sure you choose the correct operating system):
[https://git-scm.com/downloads](https://git-scm.com/downloads).

    ![](https://github.com/IncrediCoders/Python1/blob/def05c55c2cbe8e19a6aeb045db78dd6a71f02ea/Wiki%20Assets/VSC/Git%20Bash/git_download.png)

    This is for the current version of Git Bash for Windows:

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_for_windows.png)

2. Find your download in your folders and run the EXE file. The setup looks like this:
    
    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_setup.png)
    
    Click **Next**.

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_select_components.png)

    Click **Next**.

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_branch_name.png)

    Click **Next**.

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_ssh.png)

    Click **Install**.

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_experimental.png)

    Click **Install**.

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_finish.png)

    After the progress bar has finished, this screen appears, and you can click **Finish**.

3. Create a folder where you want the Incredicoders code to reside. In this case, I’ve created and named a folder on my Desktop called “IncredicodersGitDemo”.

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/desktop_folder.png)

    Right click the folder and click **Open Git Bash here** to see the app below:

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/git_demo.png)

    Find our code from the [main Incredicoders Github page](https://github.com/IncrediCoders/Python1), click the green **Code** dropdown and click the **Copy the url to clipboard** button to the right of the URL (https://github.com/IncrediCoders/Python1.git).

    ![](https://github.com/IncrediCoders/Python1/blob/ef97233a21b59a7ff9ff8ab2ddbb2108473d4457/Wiki%20Assets/VSC/Git%20Bash/github_copy_code.png)

    In the Git Bash app, type “git clone” and the URL of what you just copied. In this case, our full text looks like this:

    ```
    git clone https://github.com/IncrediCoders/Python1.git
    ```

You're done! You now have a copy of the IncrediCoders code!

## **Next Steps**

We have some additional resources for you to check out:
* [Tips and tricks for using Visual Studio Code](https://github.com/CodaKids/Python1/wiki/Tips-and-Tricks-for-Visual-Studio-Code).
* [Try the IncrediCoders Games](https://github.com/CodaKids/Python1/wiki/Try-the-IncrediCoders-Games).

If you're ready to get help on Level 1, head to [Level 1: Help](https://github.com/CodaKids/Python1/wiki/Level-1:-Help). See all the Level 1 articles at [Level 1: Turtle Map: All Online Resources](https://github.com/CodaKids/Python1/wiki/Level-1:-Turtle-Map:-All-Online-Resources).

You can also go back to the main page, [IncrediCoders: Python Adventures - All Online Resources](https://github.com/CodaKids/Python1/wiki).