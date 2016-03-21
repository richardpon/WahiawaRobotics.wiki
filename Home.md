# Welcome to the WahiawaRobotics wiki!

## Project 2: Guess the Number

A Simple game where the user attempts to guess the number that the computer randomly generates.
[Instructions](https://docs.google.com/document/d/1Ohy1-LjlmoOhCQJjd8FslX0WW2xl0B9UAdwZBk6Rcv4/edit)

### Simple Solution
[CodeSkulptor](http://www.codeskulptor.org/#user41_RJDIJtlql42XKSP_29.py)

[GitHub](https://github.com/richardpon/WahiawaRobotics/blob/master/guess_the_number/guess_the_number.py)

This solution attempts to follow the outline in the project description

### Solution using an Object
[CodeSkulptor](http://www.codeskulptor.org/#user41_RJDIJtlql42XKSP_29.py)
  
[GitHub](https://github.com/richardpon/WahiawaRobotics/blob/master/guess_the_number/guess_the_number_object.py)

This solution is a refactor. It uses an object to manage global state. The methods are structured in a way to only have side effects (print to screen), or only have inputs and outputs. Methods with only inputs and outputs is an attempt to make it easier to write unit tests.