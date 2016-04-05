# Overview

A Simple online stopwatch that tracks time down to tenths of seconds. This basic stopwatch can be started, stopped, and reset. [Original Instructions](https://docs.google.com/document/d/1-j3NSal9kDW6o4RQ-UBI3JEVr7f4NHrHGO40XjXH404/edit?usp=sharing)

# First Solution
[CodeSkulptor](http://www.codeskulptor.org/#user41_XXu6DGCr2Z_2.py)

[GitHub](https://github.com/richardpon/WahiawaRobotics/blob/master/stopwatch/stopwatch.py)

This solution attempts to follow the outline in the project description. The most complex part of this solution is the format() function, as it converts a single global variable, time_count, that represents tenths of seconds, into a string that represents the number of minutes, seconds, and tenths of seconds in the format of "2:45.1". This means 2 minutes and 45.1 seconds.

# Alternate solution
[CodeSkulptor](http://www.codeskulptor.org/#user41_XXu6DGCr2Z_3.py)
  
[GitHub](https://github.com/richardpon/WahiawaRobotics/blob/master/stopwatch/stopwatch_alternate_format.py)

This alternate solution attempts to simplify the logic in the format() function. Instead of storing a single global variable that represents the time in tenths of a seconds, it maintains four individual variables, one for each digit of the stopwatch.

The time still increments by one tenth of a second. However, only when the tenths of a second "overflows" does the second increment. This happens when we have 10 tenths of a second. A similar "overflow" happens for incrementing the ten second and minute digits. 

# Video Walkthrough

![Video Walkthrough](https://github.com/richardpon/WahiawaRobotics/blob/master/stopwatch/stopwatch.gif)

GIF created with [LiceCap](http://www.cockos.com/licecap/)
