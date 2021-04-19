Prepared by: Dylan Strohschein, Adam Chlebek, Justin Walter, Tonae Patterson

# Intended Progress:
## Dylan Strohschein
Dylan’s main focus this sprint was to clean up some API calls and only load active projects when the user needs them. This helped with speeding up the application. Dylan also setup automatic HTTPS configuration for NTime deployment and wrote some documentation to help with deployment in the future.

## Adam Chlebek
Adam’s main focus of this spring was to clean up some existing bugs and update the application to display more features. He also went through and fixed a few of the notifications that were displaying incorrectly as well as wrapping up some of the Discord Command things. Adam also closed out the remaining tickets from previous sprints.

## Justin Walter
For this sprint, Justin was mostly tasked with various bug fixes across the application, such as adding better input validation for the time entry creation form, and adjusting the behavior of the time range selector to fix a bug with the biweekly setting. In addition to this, he was also responsible for creating sets of instructions for each webpage, and for creating the help icons that users can hover over to view those instructions.

## Tonae Patterson
Tonae‘s main focus for this sprint was to I had the ability for teachers to remove students from their projects, update the discord hope command read messages, fix a small bug and minor details to contribute to the site’s appearance such as browser tab titles in the site icon.

# Progress Reflections:
## Dylan Strohschein
Dylan was able to get all of his stories wrapped up in time. In the end we were not able to have a feature complete application and are missing some pretty big features. Dylan believes that the team did get a lot done however.
 
## Adam Chlebek
Adam thinks the team was able to come together well and wrap up the project very nicely. He thinks that, as a group, they were able to put their ideas together and create a well working application. The progress was very up and down throughout the end but came together well.

## Justin Walter
The team as a whole worked hard throughout this sprint. Justin was able to get his tasks for this sprint done in time, and the project as it is now has made a ton of progress. We are still missing a few things however, and we hope that the next team we hand this off to will be able to pick up where we left off.

## Tonae Patterson
Tonae feels the team came together very well to wrap up the sprints issues, as well as the project as a whole. Tonae was able to complete her assigned issues aside from a design flaw within nebulars toggle buttons that was put into the icebox for later viewing as it was minor. She is grateful to have had her teammates guidance on some things she needed clarification on.

# Problems Encountered:
## Dylan Strohschein
Dylan ran into issues configuring HTTPS on the production server because it is not open to the internet. Dylan was unable to reach the HPC team so instead of fighting with it he was able to set up HTTPS on just the development server and provided easy to setup configurations for anyone to be able to deploy the application.
 
## Adam Chlebek
Adam ran into some issues with the TimeEntry front end view because he noticed a lot of missing features that needed to be implemented which caused this case to grow very quickly. There were also a few issues with existing endpoints that needed to be fixed as well as new endpoints that needed to be created. There were also a few issues with the data structure that caused this ticket to be cut short. 

## Justin Walter
There were issues encountered with making the tooltips used for the help messages more responsive. Once again, it seems like this is due the Nebular being a little difficult to work with at times. This problem was handled by dynamically assigning CSS properties in the Typescript file for the component whenever the tooltip was triggered or the viewport was resized.

## Tonae Patterson
Tonae faced a few minor issues in completing the issue regarding the design of nebulars toggle buttons that were unwanted as well as with creating testing for the teachers ability to remove a student but thankfully the testing issue which was most important was able to be resolved.

# Projected Progress:
## Dylan Strohschein
Dylan is planning to take a look over the documentation again to make sure that everything is going to make sense when the project is handed off to the next person. Dylan is also planning to work on the different reports and presentations due throughout the week.

## Adam Chlebek
Going into the future, Adam thinks this application will be used very well and go into good hands. Since this is the last of the Sprints, the project is out of the group’s hands and will be passed over to the University.

## Justin Walter
This next week will mainly be focused on preparing reports/presentations. Since we don't have any sprints after this, most of the team's work will be on those reports and presentations, and also handing off the project, making sure things are documented and explained properly, etc.


## Tonae Patterson
Tonae is planning to wrap up finishing details within the project over the next week as well as going over the code to ensure readability and understanding for the developers of the university that will be making use of the code.

# Burn Down Chart:
[[/Images/sprint5-burndown.png]]

# Teamwork Reflections:
## Dylan Strohschein
Dylan believes that overall the team had decent communication throughout the project. At times things did feel a little rushed and pushed to the last minute causing some chaos at the end of the sprint. Dylan believes that the PR reviews were a great way that the team was able to stay connected and keep each other's code more reliable.
 
## Adam Chlebek
Adam believes the group worked very well together and was able to complete the project in a very nice manner. Adam also thinks the team came together at a good time to wrap up some final touches and make the application a well working project. 

## Justin Walter
The team worked well and communicated with each other throughout the project's lifespan. There were a few instances where we could've probably given each other more frequent/accurate updates on our progress for a sprint, but overall our team was cooperative and hard-working.

## Tonae Patterson
As a team tonae feels she and her group have worked very well together over the course of the semester, much better than any other group project she has had despite the fact that we all come from different backgrounds and levels of experience we all managed to communicate and work effectively to complete the project.
 
# Conclusion:
We were able to wrap up a lot of things this sprint. We focused a lot on cleaning up many of the existing bugs and improving some of our existing features. A lot of the main foundation of the application was built up in previous sprints, so we were able to really focus on the smaller details to make the application feel a lot more polished this sprint.

Some things we worked on this sprint were:

- Adding and Improving the Discord Bot Help Commands
- Updating Notifications the user gets when using the application
- HTTPS and Documentation for Deployment
- Cleaning up API calls and combining existing endpoints
- Update Website Icon
- Various bug fixes (validating input, fixing console/loading errors, only loading certain data when needed to improve performance, etc.)
- Expanding functionality across the application (being able to delete time entries, adding help pages, etc.)

Wrapping up this sprint was very nice because we were able to see the amount of progress we have made over the past few months. This included some of our bugs that we fixed as well as some of the updates we made to the design part of our website. Our team was able to work well together to wrap up this last stretch of the project.
