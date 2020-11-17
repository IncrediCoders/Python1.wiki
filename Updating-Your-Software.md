## Visual Studio Code
VSC is automatically set up to auto-update for macOS, Windows, and Linux users. Whenever a new release is available, VSC will immediately update it whenever you open up. 

Additionally, VSC by default will auto-update extensions as newer versions are available. 

## Python 
If you'd like to update your version of Python to the latest one, navigate to [Python.org](https://www.python.org/downloads/). This page will always have the latest version of Python. Select your OS and download the installer. 

### Windows and macOS
From there, you can follow the directions back on the [Install Visual Studio, Python, and Pygame](https://github.com/CodaKids/Python1/wiki/IncrediCoders:-Install-Visual-Studio,-Python,-and-Pygame) page to download the new version of Python. 

### Linux


## Pygame
In order to update your version of Pygame, you will need to uninstall the current version and then download the newer one. 
### Method 1 
1. In a Terminal in VSC, type and enter the following command: `pip uninstall pygame`. A long list of files related to the pygame module will show up, and there will be a prompt confirming uninstallation. Enter `y` and pygame will finish uninstalling.  

### Method 2
1. In a file explore, you will need to navigate to the location of the Pygame module. The address will be similar to this: `C:\Users\username\AppData\Roaming\Python\Python38\Include`
> **Note:** The AppData folder where Python is located might be under Local, LocalLow, or Roaming. For my computer, it was under Roaming, but for you, it could be different. 
2. In the **Include** folder, there should be another subfolder called pygame. Delete it. 
3. From there, you can follow the directions back on [Install Visual Studio, Python, and Pygame](https://github.com/CodaKids/Python1/wiki/IncrediCoders:-Install-Visual-Studio,-Python,-and-Pygame) page to download the new verison. 