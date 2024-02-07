Wiki


Functions 
completed all the basics tasks below
add user 
load user
create task
display users list of tasks
delete task
update task 
Not implemented
Delete user

Language chosen:
Python was the language I chose to use. it is one of the ones I am more familiar with as well as it being decent for writing smaller projects.

architectural pattern
Model View Controller. chosen because I felt that it would work nicely with a small application like this that has a user interact with a UI as well as deal with data persistence. and it did work out decently. I did make a few changes though since view was pretty universal. Further improvements to be made would be further abstracting model view controller into separate files. 

Data Persistence:
At the start I was using a dictionary to hold things, how ever this had to be swapped out with something more efficient. For this I choose to use 'sqlite3' from python. I am pretty sure this can be swapped out if needed and only thing that might need to change is the query strings them selves. improvements might be moving query strings into a centralized spot in the code but not fully sure. 

UI API used:
Tkinter from python was used. It is pretty basic and I had some experience working in it already. I think with better abstraction it can be swapped out pretty smoothly with a different one though. It does have a number of things that could be improved on itself, which I might go back and make it look better.



testing: 
testing was a bit lacking for this project. At the start it was going well but I ran into problems testing the back end and ui once sqlite3 and Tkinter was added. Improvements in this area would be good for the future functions that did not rely on either of these did a better batch unittesting though.


