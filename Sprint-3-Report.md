Prepared by: Dylan Strohschein, Adam Chlebek, Justin Walter, Tonae Patterson

# Intended Progress:
## Dylan Strohschein
Dylan’s main focus for this sprint was creating the API calls for all the reports, creating a shared time frame picker component that all the reports would use, and creating the main report screen that would display high level information about the projects a user was a part of. Dylan also assigned himself a bug that related to the email being case sensitive on the login screen.

## Adam Chlebek
Adam’s main focus of this sprint was cleaning up some existing bugs and features as well as upgrading some of the existing features. He went through and fixed some Auth issues that existed in the previous story and cleaned up some of the existing bugs from deployment. 

## Justin Walter
Justin's main focus for this sprint was the Project Details page. He had to use the research conducting about charting libraries from the previous sprint, and apply that knowledge to choose an appropriate charting library to use for the project overview charts that he needed to add to this page. He also had to add the hour totals for each user to this page, which needed to be integrated with the shared time range picker component so that changing the date range on the timer picker would also update the hour totals.

## Tonae Patterson
Tonae’s main goal for this sprint was to create the report details screen, to allow users to have a breakdown of each project and all users on such projects time entries. Tonae also wanted to correct the fixed display of the website on zoom in/out and different screen size, and add the users name to the navbar.

# Progress Reflections:
## Dylan Strohschein
The team was able to get most things done on time however it does look like some tasks will be brought over into sprint 4. Dylan is slightly worried about some Sprint 2 things that are not finished however each sprint, all the team members are getting better at defining stories that can be worked in parallel to make progress as smooth as possible. Dylan believes that we should be able to make up any tasks that the team did not finish in sprint 4 as it overall seems to be a lighter sprint.
 
## Adam Chlebek
Adam thinks the team is on track for finishing the project with everything intended. As a group, they were able to come together with a lot of different ideas and build up a very well working project. Each team member worked hard on their section and the workflow has gotten better.

## Justin Walter
The project still seems to be going pretty well. We're making a lot of progress each sprint, and the time tracker seems like a working application already. This sprint was a little rough, for Justin the second was challenging due to other schoolwork and burnout reasons, and for some of the others on the team, a couple stories will have to be carried into next sprint. Next sprint is still totally manageable however, and Justin believes that the team is still in a really good place currently with the progress made so far.

## Tonae Patterson
Tonae was not able to stay on the intended schedule she had planned for herself and as a result she did not finish her main sprint in a timely manner. Though as a team she feels like everything is on track and everyone is putting in the required effort to ensure things are completed. As we get further into the semester the workload is becoming lighter and that is apparent.

# Problems Encountered:
## Dylan Strohschein
Dylan believes that most of his tasks went relatively smooth this sprint. The only story that was a little more tricky then the others was the shared time frame picker component. Dylan had some troubles with all the different date math as well as providing the desired functionality to link the shared components to everyone else's pages. Dylan is still relearning some of the intricacies of Angular as it has been a while since he has worked in it.
 
## Adam Chlebek
Adam ran into some issues with synchronous calls on the Refresh Token that caused the API to get called on loop. This had to add on a lot of research but, after thinking the solution was found, there was a new problem that was brought up. Adam also ran into some css and sizing issues that were looked over in previous issues, that were fixed this sprint.

## Justin Walter
Many of the problems faced during this sprint for Justin had to do with layout and styling. Prior to this point, Justin had worked a lot more with the backend side of the project as opposed to the frontend, so there was a lot of getting familiar with the layout and theming of the pages. There were also a couple occasions where adding or changing something would mess up the entire layout of the Project Details page, and he often had to work through those issues to understand and fix them.

## Tonae Patterson
This sprint Tonae encountered problems with understanding how nebulars child view tree grid components work with there being little documentation on nebulars components it can be difficult to grasp without example. Tonae also encountered problems with understanding how injection works in angular, but thankfully she had a teammate with great knowledge on the topic to direct her.

# Projected Progress:
## Dylan Strohschein
Dylan believes that the sprints in general seem to be getting less and less work leaving more time for things like bug fixes or enhancements to past stories. He believes that overall the current system of creating a new story when a bug is found and then allowing people to pick them up if they have extra time during the sprint is the perfect way to intertwine but fixing with the sprints main goals. For the next sprint Dylan believes that the stories for large visual overalls will significantly improve the application. 

## Adam Chlebek
Adam believes that wrapping up the incoming sprint will help clean up a lot of bugs and bring on some new issues that will start bringing the project together. Since the last two sprints involve some other features, as well as bug fixes, Adam believes that the project will be good to go very soon. A lot of new features and integrations will be brought on during this next sprint.

## Justin Walter
As the project continues to progress, more of the stories are becoming about improvements, changes, or bug fixes, and less about big feature updates. This means that the next couple of sprints will probably be lighter, with more of a focus on polishing things up, and catching anything we missed before in previous sprints. A lot of the big parts of the project we've already worked out, so we'll have more time to focus on smaller details about the project going forward.

## Tonae Patterson
Tonae will be updating any remaining design issues this sprint, as well as completing her assigned issues. She believes the final product of this project will be great as things are really coming together, and also expects this sprint to go a lot smoother than the last as she is no longer behind in her work in other areas.

# Burn Down Chart:
[[/Images/sprint3-burndown.PNG]]

# Teamwork Reflections:
## Dylan Strohschein
Dylan thinks that the team is doing a good job working in parallel on their tasks and convening when the team members get help from each other but some of the general conversations about the project have gone away so communication does seem quite a bit more sparse. He believes that update meetings are perfect for updating each other on progress and enforcing communication about what they are all working on.
 
## Adam Chlebek
Adam thinks that the team communication is going very well and the meetings help us grasp how things have been going. With the semester starting to wrap up for everyone and people starting to plan for post graduation, schedules have filled up quite a bit so Adam personally thinks a few of his stories needed to be focused on more. However, the team in general has done a great job focusing on their tasks and asking for help when needed.

## Justin Walter
Justin still believes that the team works really well together. Communication hasn't felt quite as prominent as it did earlier in the project, but this is likely due to everyone having a lot on their plate at the moment, which is pretty common around this time of the semester. We're still able to talk with each other and work out issues and approve pull requests, even if the communication does feel a little slower than it did previously.

## Tonae Patterson
Tonae believes that the team has continued to work great with one another and has gained stronger communication throughout the course of the semester. She thinks the project has been so successful due to their meetings two times a week that really keeps everyone on track and motivated to continue on putting forth hard work until the final product.
 
# Conclusion:
We got a lot done during this sprint. Specific features we added this sprint were:

- Adding the API endpoints necessary for creating reports
- Implementing invite code functionality
- Creating a time frame picker component that can be used on multiple pages
- Adding charts to the project details page
- Adding the user's name to the navbar
- Created the main reports page
- Added the hours column for each user to the project details page
- Implemented the ability to edit a project's description on the project details page

We were also able to get a couple bug fixes in this sprint:

- Adding/removing project tags and cancelling the changes will now put those tags back without having to refresh the page
- Zooming in and out on the page no longer messes with the layout
- The email part of the login screen is no longer case sensitive

This sprint was definitely a challenging one, but we made a significant amount of progress and the project is still getting done at a really good pace. With the next couple of sprints likely being a little lighter, we'll have more time to really polish things up. Our team is still working together well, with each team member attending the meetings and communicating during the sprint. We're expecting this upcoming sprint to go really well, as we'll have more time to address some of the smaller things that we didn't have time for in previous sprints, and the issues that we couldn't get to for this sprint.