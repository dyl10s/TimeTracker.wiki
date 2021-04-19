# NTime - GVSU Time Tracker
## Team
Adam Chlebek, Dylan Strohschein, Tonae Patterson, Justin Walter
## Sponsor
Grand Valley State University
## Zoom Link
[Zoom Poster Meeting](https://gvsu-edu.zoom.us/j/96738172136?pwd=eXBRWGZ0VDJrVVI2d0NyaTRjNnc1Zz09)
## Zoom Password
149149
## Abstract
NTime is a time tracking application to be used by students and faculty to track time spent on projects. Users can join projects, and are able to log and manage their own time entries for the projects they are a part of. Any user is able to create a new project, and manage their projects by viewing all the time entries for a project, archiving a project, as well as having the ability to create and view custom reports of time entries. Custom reports can involve viewing a project's time entries for a specific range of dates, the breakdown of how hours were spent, and how much time each team member contributed. The project was designed for internal use at GVSU, as the application will be deployed to GV servers, and access will be granted only to Grand Valley students and faculty. However, NTime is also completely open source with documentation for anyone to get the project up and running.

The NTime application has several different major components. A Postgres database serves as the backend, which stores all of the time entries, user accounts, projects, etc. The frontend is web-based, and created with Angular. The frontend communicates with the backend using the API calls created with C#. A Discord bot that provides similar functionality to the web side of the project through a command interface was also created. Users can use either the Discord bot or the web interface to manage time entries in NTime.
