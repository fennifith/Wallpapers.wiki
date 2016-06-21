# Getting Started
Goes over stuff like downloading the repo and changing the package name.

## Downloading
If you don't already have it installed, you will need to have [Android Studio](https://developer.android.com/studio/index.html) installed. I recommend setting this up first because it generally takes a lot of time.

### Step 1: Fork the Repository
If you want your project to be shared on github, click the button marked 'Fork' in the top right hand corner of this page then follow step 2A. Otherwise, go to step 2B.

### Step 2A: Choose a Git Client
- Android Studio's built in client: you will need to have [git](https://git-scm.com/downloads) installed if you don't already. After that, open Android Studio, go into File > New > Project from Version Control > Github, and copy and paste the url of your new forked repo into the dialog that appears. It should be something like "https://github.com/[your username]/Wallpapers.git".
- [Github's client](https://desktop.github.com/): Click the '+' button in the top left corner of the window. Go into the 'Clone' tab and select 'Wallpapers' in the menu that appears. After it finishes downloading, open Android Studio and go to File > New > Import Project, and find the folder that the project downloaded into.
- Git Bash: Well if you chose this option I hope you know how to use it because I have no idea. Good luck! ;)

### Step 2B: Download
Click the green 'Clone or Download' dropdown in the upper right corner of the repository's main page, then select 'Download ZIP'. Once downloaded, unzip the contents into a different folder. Open Android Studio and go to File > New > Import Project, and find the folder that the project downloaded into.

## Changing the Package Name
### Step 1:
On the left side of the screen there should be a panel with a list of folders in it. Click the settings icon at the top of it and make sure "Compact Empty Middle Packages" isn't checked. 
### Step 2:
After that, go into app/java/com/james/wallpapers in the panel. Right click on the folder titled 'james'. Go into Refactor > Rename, and change it to the name you want your project to be published under. 
### Step 3:
Then open app/manifests/AndroidManifest.xml. Near the top of the screen there should be an attribute titled 'package="com.james.wallpapers"'. Change it to "com.[something].[something else]" based on what you just renamed the folders to. Do the same for the applicationId attribute in Gradle Scripts/build.gradle (Module: app). 

[Next Page](https://github.com/TheAndroidMaster/Wallpapers/wiki/Changing-Resources)

