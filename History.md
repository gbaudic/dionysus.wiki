# History 

The main purpose behind the development of Dionysus, back in the summer of 2011, was to replace an older program by a new and cleaner code with more features.

## What did the 'original software' do?

The original software was basically about account management: you could create users, perform a search among the database, and add/remove credit to user balances by typing the value you wanted to add/remove. The software was password-protected to ensure only authorised students (pub managing team) could access it. The user database was stored in clear (like the password file) as a regular text file (no particular markup language). Deletion of users or changes affecting other fields than the balance had to be done manually on the text file.  
It suffered from a round-off bug which sometimes turned 8.10 into 8.10000000000001 when adding or removing credit, and required manual intervention on the text file. Furthermore, saving the database after each operation took a few seconds, despite the limited number of lines in the file (< 200).

## What does Dionysus do?

Dionysus aims to implement the existing functionalities of the 'original software' into a new and cleaner code with more features and without its bugs. The main purpose behind it was to save time.  
For this purpose, it features an inventory system, designed to save the pub management team hours each week going through the stocks to see what needed to be bought. It also has a sortable list of all users, allowing to see at a glance who has a negative balance instead of going manually through the whole text file (approx. 150 entries) and note down the names. It features a list of articles with quantities and prices, so you did not have to search very far in case you did not remember a price.

## Did it work well?

Let's face it: not really. It quickly proved to have nice functionalities and a clear interface, but it was too slow and complicated to be used in real life situations. For the inventory system to work well, all articles have to be entered when they are bought or sold, which is almost impossible during late-night parties where several people are requesting drinks at the same time and do not want to wait more than 0.1 s before they get angry. Having to select the quantity and the price code each time for each article was the main reason for the software slowness, the code itself was sufficiently fast. 
Dionysus 0.1 also had some unpleasant characteristics (database stored as binary and not as human-readable text, incompatible with the 'original software'; buggy password system), so the original software remained in place and Dionysus went on a huge rest on my hard disk for more than one year.

Consequently, when I dived deep in my file system and found that Java source which is the first piece of software actually doing something that I ever wrote, I thought it would be useful to release it as an open-source software. It may be useful to someone one day...