# MVC Plan (Sarah)
This Wiki documents my MVC/creative process towards the TutorVUE site. 

## Phase 1
In Phase 1, I'll be cleaning up my code and adding additional features that are needed for the backbone of the other Phases. 

- **Add search to the Navbar: ** Our current search is on our "search" page, I'll be moving it to the navbar using the deployment from the presentation
- **Update the tutoring pages to have better formatting: ** While our tutoring pages have content, its difficult to read because there's no white space. I'm going to format the pages to have better styling
- **Update the models to match the new database: ** Our model page is largely inefficient and has lots of obsolete code, I'll be cleaning this up so the next phases can be more efficient. 

## Phase 2
In Phase 2, I'll be setting up some critical features for our site. 

- **Creating a working profile backend: ** While the database is set up and can be pulled, its largely buggy and needs to be fixed. The Profile needs to display all of the users data. I predict this will take up a large amount of coding time. 
- **Have the tutors page pull from the database: ** Our current tutors page is hard-coded. Instead, I need to populate the database with the same information and use thymeleaf and for loops to populate the page with the correct information. 

## Final
In Phase 3, I'll be finalizing some extra features for the site. 

- **Add profile pictures: ** I'm going to create a way to add profile pictures to users. This might be difficult because I'm going to need to figure out how to dynamically upload images to the site. 
- **Scheduling meetings between meetings : ** I'm going to add a table to the database "scheduling" that creates connections between users that means they have scheduled a meeting. This will be displayed on the respective profile pages and will represent a tutoring system.
