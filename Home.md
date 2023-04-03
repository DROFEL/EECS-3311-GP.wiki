# Project Management Software
### EECS 3311 - Software Design
_Last Updated: 03/09/2023_

_Authors: Patrick Qi, Apurva Singh, Georgy Retinskiy, Mehrsa Khoshpasand, Preet Patel, and Richard MacLean_

***

The **project management software** maintains information about project
development processes such as tasks, sub tasks, team members, and their assignments on
tasks. Similar to Jira, it allows members to submit tasks for manager's approval and later
assignment. Like Github, it will store a number of pre-made and custom tags on each task and
which enables them to be sorted.

***
## How it works

As of iteration 1, on startup the user will be greeted with the _Project Board_ view. Here, the user is able to create new projects using the _Create New Project_ button. Once a project is created, a button will appear next to that project allowing the user to open it. This brings the user to the _Project_ view. In this view, the user is able to add tasks to the project using the _Add New Task_ button. The user can change the name and description of each task.

As of iteration 2, the major changes created in our program from the user's perspective is the added functionalities such as proposing new tasks as a team member, accessing the task status as a team member, sorting the tasks by their status, and updating the task status. As requested by the client, we also added the option of sorting tasks by their priority. These changes were done by updating the structure of the program in order to be able to update and improve the code and the functionality more efficiently. In contrast to iteration 1, we also have implemented the database for the program; therefore, the actions done by the user are reflected and saved into the database. Additionally, we have included a more refined User Interface design created by Figma to ensure smooth and pleasurable user experience. The code is Unit tested using a white box method to ensure a problem free operation of the system. 

For iteration 3, I started to rework the GUI fxml files (title screen, info prompts, project view) as many were statically positioned. Now many of the windows adjust accordingly of the window being resized, and have new `ActionEvent` handlers for additional functionality. 

***
## What is needed

The program is based on Java; hence running the program requires the machine to be compatible. The Database also uses SQL and is needed for running the program. Upon starting the program, the user is faced with the starting menu with the option to create and manupilate projects and tasks.  