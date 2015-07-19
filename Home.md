# Welcome to the Modulo7 wiki!

Please have a look at the Modulo7 Readme.md to get a better understanding of what this project is all about. 

## Build instructions

Modulo7 uses the most modern tools available for build and release. 

### Prerequisites:

1. Gradle build tool (v 2.4 or later) : You can find the gradle build tool installer and information here:
[Gradle](https://gradle.org/gradle-download/) 

2. OpenCV : The project needs the opencv library natively installed, as it is not available in maven repo:
[Opencv](http://opencv.org/downloads.html)

3. Java 1.8 - While there is no particular reason as to why Java 1.7 wont work, I have kept the versions as current as possible. Set JAVA_HOME = JDK Location of java 1.8 so that gradle can pick up the correct SDK.

4. Python 2.7 : I have not developed for python 3.x as most opencv documentation using python bindings exists in python. My ultimate aim is to port all the code to opencv C++ and deprecate the project's python bindings to opencv (Python is only used for opencv operations)

### Instructions for build:

1. Set environment variable OPENCV_HOME to installed location of opencv
2. run gradle build on command prompt. It will create all the required native libs and jars required. 
