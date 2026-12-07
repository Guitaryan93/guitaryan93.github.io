---
layout: post
title: "Analysing Log Files"
categories: python programming
---
Log files. They can be invaluable! They can also be useless, poorly structured, hidden somewhere you will never find them, or (worst of all) overwritten by each job after it runs...

ChatGPT has decided that the next project is to create a program that can analyse log files and return useful data to the user. This is cool because it is something that I can actually use at work, and something that could be expanded upon indefinitely. I have already learned so much just from doing a little research! For example, the software design concept of using Strategy Pattern!

# Strategy Pattern (aka Policy Pattern)
This is a very cool design pattern where you select an algorithm at runtime. So for our log analyser we can take the log file that the user wants to analyse, give it a little sniff to work out what it is, then pass it to the most ideal parser for the filetype.

If the user passes a log file into the program that looks and sounds like JSON then we can run it through the "JSON parser". If it is a plain text log file we give it to the "PlainText parser". If the logfile is auto generated from a known program with specific formatting then we can pass it to a special parser for that programs files. And if we don't know the format then we push it to the "Default parser" to get what we can from the log file.

# Building Tools where the Files live
I have been thinking about this project for a little while trying to work out what the best way to design it might be. I imagine that the people who would use something like this are sitting on a command line all day interacting with log files via `grep` and other Linux tools, so why not make this a command line tool. Meet the log files where they are at!

Luckily, Python has a library for handling command line arguments called `argparse`. We are going to try and make it feel as native to a Linux system as possible. The program should be able to accept parameters, offer help, accept flags for different functionality, and should be able to pipe input/output to/from other Linux commands.

At the moment I am only designing things and trying to come up with the project structure and a game plan. As soon as I find some free time I plan on getting stuck in with this next project! It is probably going to take a lot longer than a couple of evenings, so this blog is going to become more of a devlog for the time being. I think it will be easier to digest that way too anyway!
