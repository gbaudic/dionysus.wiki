# Welcome to the dionysus wiki!

Dionysus was originally written in the summer of 2011 as a new program to manage a student pub at my university. It was designed to replace and enhance a previous piece of software -- also in Java -- whose source and author were unknown. At that time, my level of Java was sufficient to make something that worked, but there were definitely areas for improvement.

The primary language used during development was French; consequently, the software has been entirely translated (code comments, GUI, variable names) into English before being released. There may be some strange variable names in the code due to incomplete translation operations. 

As a pub management system, Dionysus keeps track of a user database, as well as articles in store and transactions. Databases are stored as binary .dat files in order to keep the system requirements and dependencies as low as possible, and because this was sufficient at the time the code was written. CSV exports are planned as a functionality to be added in a later release (probably v 0.4). Dionysus only relies on the Java standard library, and the program size is also very small.

Quick links:

* [[User documentation]] gives you a brief overview of what the software can do, and how to do it.
* [[TBD]] is a list of features I plan to add or improve. You may also want to have a look at the open issues of the project.
* [[History]] provides an insight into the early work and the motivation behind the project.

Have fun!

Please remember that the software is alpha quality, so it is definitely not bug-free. Do not hesitate to open an issue or make a pull request if you find/correct a bug.  

Also note that the binary database format which is used is not yet stabilized, which means some features may be added or removed between versions, making formats incompatible with other versions of the software. I will try to announce this in the CHANGELOG, but please keep this in mind when considering to adopt a more recent release. 
