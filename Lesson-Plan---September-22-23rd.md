# Programming Lesson Plan
What follows is the lesson plan for the September 21st weekend.
General outline is as follows:

1. Architecture overview.
2. Intro to writing code.
3. How we can split up the work.
4. Pair programming for the win.
5. Code Review Guidelines.

## Architecture Overview

**To the Leader/Teacher**: Please walk the members through the Architecture, referencing the actual code (currently in Robot2.java). Make sure to explain the reasons behind why the code needs to be split into a _main_ class and a _controller_ class system. Focus the explanation on the ability controllers provide to allowing multiple people to write the code at the same time. Sample explanation below.

--------
The new style of code's goal is to allow multiple people to edit the code simultaneously. This way more people can be involved and the work can be split up.

The proposed architecture features a main class (Robot.java), and controller classes (DriveTrainController.java). The controller classes are registered with the main class in a consistent manner, and all of the logic for the robot sits in separated controller classes. Note: This is not the _ideal_ separation, simply a first version take on the problem. I advise all Programming students to think about other mechanisms that can be used to enable this type of separation that allows people to work together, and submit them via issues for discussion!

## Intro To Writing Code
See the other document: [Code Philosophy](https://github.com/6238/2018-robot-code/wiki/Code-Philosophy).
**To the Teacher/Leader**: Make sure to walk them through code style, and field any other questions that come up from going through the coding philosophy.

## Splitting up the work.
These are the modules that need to be written in this controller fashion.

1. Elevator movement.
2. Intake system.
3. DriveTrain

If I missed anything, please edit this document and add it to the list. Each list item is a single component or feature of the robot, something that can be easily split into a self sustainable part.

## Pair Programming

For each of the items in the section labelled Splitting up the Work, assign two people from the programming team to the module. Make sure that these two people work on a single laptop together. Pair programming is all about having both people look at the screen together, comment about the style of the code, helping each other write comments, etc. Make sure people are having healthy discussions about what they are writing and why together.

## Code Review Guidelines
Be nice, and remember that its designed to help each of us grow.

## What if things don't work.
So there is the chance that my new system of splitting this up doesn't work. I haven't actually tested the split, but, given how the code is supposed to work, I feel pretty confident that it should deploy successfully. If you have any doubts, keep the code, but copy the logic into the old style of code to test.