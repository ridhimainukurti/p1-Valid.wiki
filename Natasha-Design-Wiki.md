# Idea: 
For our MVC project, I will be implementing all our FRQs from repl to IntelliJ, with modifications to ensure user input. They will all be presented on a page on the website with my prior group. In addition to this, I will be implementing a messaging system for my previous PBL group that is able to allow users to contact tutors on the website or be able to ask for help in general.

# Design: 
## FRQs - 
On my about us page, I will transfer code from repl to IntelliJ, including necessary modifications to files. It will use the template already used on my group's website and still look presentable while running the needed functions.

## Messaging System - 
I will create a database to store users as tutors and tutees and implement an instant messaging system through this for those users. They should be able to then contact each other making the website more accessible and easy to use for different types of tutoring on our campus. Each tutor will be seen by the mentees on their own page, but none of the mentees will be shown in order to keep their privacy as students.

# Code plan:
We will be implementing the concepts of Model, View, and Control in my code plan.
 
## FRQs -

Model: Will be the java classes that we wrote from each FRQ on repl, where each individual FRQs rules were set. All FRQs will be running directly on the about page and easily accessible.

View: This will be the HTML code that creates the front end of the website. We will use HTML and CSS to make the page pleasing and easy to follow and guide.

Control: This will be the main controller that connects the ALL backend java files to the frontend HTML. This is where all the action will take place, where all FRQ's will be pulled together to have user input choose which FRQ they'd like.

## Messaging System -

Model: This will be the CRUD database that will store all user input information. This CRUD database will be column oriented. We will have a JDBC, which will help define how a client accesses the database; it will help us only allow for the users to view the table and not edit other user input. We will use the cap theorem to ensure the identities of our users are correct and not inappropriate.

View: This will be the HTML code that creates the website on the frontend. We will use HTML and CSS to make the page pleasing and easy to follow and guide. CSS will be used on the table that stores all user input, as well as to design a nice clicker that users will be entertained by. We will use CSS to design the table to have different sections to input user data.

Control: We will have a controller that will connect backend CRUD database to frontend View.

How idea fits into project: The project with my previous group includes a tutoring site but it has yet to be able to be accessed by actual users and it would be difficult to discuss back and forth from another messaging platform.