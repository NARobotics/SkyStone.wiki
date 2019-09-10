
# What’s going on here?

Welcome to the first edition of the NA programming guide created after the 2018-2019 season. This will *hopefully* get you to the point where you feel confident enough to get out there a start coding. I promise you it’s not as hard as it looks. I learned 90% of my stuff on the job and now I am here to share it with you. This guide will be filled with links and references so explore to your heart’s desire.

# Table of Contents
### How do I start
#### [a. Installing Android Studio + Downloading FTC Project](https://github.com/NARobotics/SkyStone/wiki/Getting-Setup#a-installing-android-studio--downloading-ftc-project-1)
#### [b. Setting Up Workspace](https://github.com/NARobotics/SkyStone/wiki/Getting-Setup#b-setting-up-workspace-1)


***

## How do I start?
### a. Installing Android Studio + Downloading FTC Project

The first step is installing Android Studio. You can download it [here](https://developer.android.com/studio/). Once downloaded, run it and say yes to whatever it asks you.

Next you need to download the custom FIRST base code. You can find the most updated version on their [GitHub](https://github.com/FIRST-Tech-Challenge/SkyStone). There are several ways you can continue. You can download a static zip file (one that will not update when FTC makes changes to the version numbers and will not be intractable by your teammates) or you can use GitHub to have a dynamic file system that allows for collaboration.

#### _Zip File_ 
This is an easier setup, but has the downside of not being able to share your code. I would _highly_ recommend you do the GitHub set up way instead.

Next you need to download the custom FIRST base code. You can find the most updated version on their [GitHub](https://github.com/FIRST-Tech-Challenge/SkyStone). Click clone or download -> Download Zip. Extract the file inside of the zip and name it something you will remember.

They have an in-depth setup guide for your android studio [here](https://github.com/ftctechnh/ftc_app/wiki/Android-Studio-Tutorial) if you get lost.

#### _GitHub Desktop_

https://desktop.github.com/

GitHubDesktop is super useful as it allows you to push/pull changes in mere seconds. Once downloaded you can login and clone an existing repository (our repository is "SkyStone" under the NARobotics organization). Once cloned, you can open your android studio and open the project from inside of your git folder (C:\My Documents\GitHub\SkyStone). Any change you make in android studio can then be saved and committed using the GitHubDesktop app (requires a description to upload).

Here are some useful links on how to use GitHub (the online file storing platform) and Git (the code making it all work). If you are comfortable with GitHub and are interested in learning Git I would highly recommend taking a crack at it. Git is usually faster but less user friendly. There are many platforms you can use Git on:
* GitHubDesktop (easiest to use)
* GitKraken (nice UI for visualizing branching)
* GitBash (command line style) *my preferred platform*

[Intro to Git Project Flow](https://guides.github.com/introduction/flow/)

[Git Command Line Guide](https://rogerdudler.github.io/git-guide/)

### b. Setting Up Workspace

Once Android Studio is done doing it’s thing, open the file you downloaded from github.
Import existing file -> “FolderName”
or
File -> Open -> “FolderName” and click OK

It will run some stuff in the background. Eventually windows will start to pop up in your bottom right corner or in your console (see picture below) asking you to update or import things (gradel needs a lot of additional files that are not contained within your initial download). Click on them and keep progressing through their windows.

[[Image]](http://prntscr.com/kvheci)

Once the popups and error messages have gone away, we can continue. 

Under [ FtcRobotController -> java -> org.first -> external ] double click on the basic iterative op mode. Look at your main window and see if there are red lines under anything. If your screen looks like the picture below (no red lines), then you are good to go. If there are red lines, it means something has not been imported correctly, in which case restart Android Studio and see if it prompts you with any more downloads.

[[Image]](http://prntscr.com/kvhf4e)

tl;dr - Red lines = you did something wrong



### Useful links I'll write about later.
http://ftctechnh.github.io/ftc_app/doc/javadoc/index.html

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

