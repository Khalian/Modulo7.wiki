# Welcome to the Modulo7 wiki!

Please have a look at the Modulo7 Readme.md to get a better understanding of what this project is all about. 

## Build instructions

Modulo7 uses the most modern tools available for build and release. 

### Prerequisites:

1. Gradle build tool (v 2.4 or later) : You can find the gradle build tool installer and information here:
[Gradle](https://gradle.org/gradle-download/) 

2. Opencv : The project needs the opencv library natively installed, as it is not available in maven repo:
[Opencv](http://opencv.org/downloads.html)

### Instructions for build:

1. Set environment variable OPENCV_HOME to installed location of opencv
2. run gradle build on command prompt. It will create all the required native libs and jars required. 
