# Opencv

Opencv is a computer vision library and is primarily used for the sheet music transposition work to modulo7 lines and songs. 

Some of these instructions will help you deploy opencv very quickly:-

I used these scripts to install opencv 2.4x versions directly

https://github.com/Khalian/Install-OpenCV (forked from - https://github.com/jayrambhia/Install-OpenCV)

Follow the instructions in this repository to install a version of opencv(preferably v2.4x). Alternatively you might choose to build opencv via alternate means. As long as the include and lib files are properly deployed, it should be fine.

Set the opencv environment variable OPENCV_HOME to your working opencv installation.
e.g. export OPENCV_HOME=/usr

# Gradle 

Gradle is an end to end solution for building and deploying artifacts. Please use gradle v2.4 or higher for the purposes of building Modulo7.

You can download gradle from : https://gradle.org/

Once you download gradle you can perform various build and install instructions.

gradle build - Builds the entire project
gradle clean - Cleans up the repository
gradle idea - Creates an intelliJ project, that devs can use
gradle eclipse - Creates an eclipse projec that devs can use