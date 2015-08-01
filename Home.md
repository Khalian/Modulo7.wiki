# Welcome to the Modulo7 wiki!

## What is Modulo7

Modulo7 is an research attempt to build a Higher level MIR engine (Music Information Retrieval Engine) using music theory and natural language principles. Most music recommendation engines take into account user feedback for recommendation and analysis purpose. At the heart of every user's choice on which song sounds good is a solid objective music theoretic basis on which the user "likes" a particular song. Modulo7 leverages these concepts to make a bleeding edge music analyzer. Similarly most MIR engines rely on low level features instead of higher level music theory constructs/.
Modulo7 is still in active development and not ready for consumption. 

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
3. run gradle idea on command prompt. It will create the required intelliJ project which you can then import. Alternatively you can type grade eclipse for eclipse project. 

# WIKI is under construction. You can expect the architecture to be posted next. 
