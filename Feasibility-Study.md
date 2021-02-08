# Overview

NTime is a time tracking application to be used by students and faculty to track time spent on projects. Students will be able to log and manage their own time entries for the projects they work on, while faculty will be able to assign students to projects, view all of their students' time entries, and organize/ archive projects by semester. All users will have the ability to create and view custom reports of time entries in NTime. Though unlike faculty, students will only have access to their own time entries as well as the entries of their teammates. At this time, the project is only designed for internal use at GVSU, as the application will be deployed to GV servers and access will only be granted to Grand Valley students and faculty.

# Languages

For this project we will be using C# for the backend as it is a statically typed language and has a plethora of built in features that make building a backend for a web application very easy. For the front end we will be using HTML, TypeScript and SCSS. We picked TypeScript over Javascript because TypeScript allows for static typing making the code more easily manageable and readable. SCSS is being used over CSS to allow us to create variables and use nested syntax which again keeps our codebase maintainable and reliable.

# Libraries, SDKs and APIs

In order to keep our project free from any external dependencies, we plan on not using any externally created APIs. We will be using Angular and the UI framework Nebular to help construct our frontend. On the backend we will be using EntityFramework which allows us to create the database, run queries and easily duplicate the schema to production without having to write any SQL. Docker will also be used to containerize our application which makes deployment very easy.

# Database

We have chosen to use Postgres as our database. This is a flexible open source SQL database that should allow us to easily store and retrieve the information for our project.

[[/Images/schema.png]]

# Code Repository Organization

Our repository will follow a basic release pipeline that consists of a development branch and a master branch. After each sprint is released, the development branch will be merged into the master branch. When a developer wants to make additions to the code base they will first create a new branch off of development and then once their changes are complete, create a pull request back to the development branch.

# System Organization

Our system will be very similar to a typical web application. We will have a frontend website which the user will interact with. When the user performs any actions that require information from the database or updates information we will make an API call to our backend server. The backend will communicate with the database and then return any needed information to the frontend.

[[/Images/system-organization.png]]

# Protocols

We will be using the standard http protocol for communication between the website and the API. The database and the API will communicate with the standard npgsql library which will handle all the communication.

# Development

For development each person is planning on creating a local development environment on their own machines. This includes setting up the Postgres database and the frontend and backend servers, and having them all running at once. We will also have 2 additional environments that will be running our code: A production environment that will be hosted on the GVSU servers, and a development environment that will be hosted on AWS. When code is pushed to our development branch on Github, the code will be tested, compiled, and then automatically deployed to the development environment. The production environment will have to be manually deployed as the server is behind a VPN. However, deployment for production will only need to be a 1 line command that will pull down the latest production code and begin running it.

# Non-trivial Requirements

Slack and Discord each have their own approach to handling integration, so integrating our web application with both will not be as simple as it seems. Slack has great capability in terms of integration especially for work related applications, whereas Discords capabilities might be a bit limited, but the app can perform impressive tasks with the help of its bots. To integrate our application with Slack we will be creating a slack app and to integrate with Discord we will be making use of Discords “bots”. These methods will allow users to access the NTime application internally by slash command.

# Mockups

When users visit the NTime site they will be presented with the landing page, which will allow them to view details about the time tracker, such as features and integrations. Returning users will be provided the option to login to their existing accounts, and new users will be provided the option to sign up and create a new account. Newly created accounts will automatically be registered as faculty and given the ability to generate invite codes to distribute to their student users. Aside from invite codes, faculty accounts will also be able to create and manage student projects and like student accounts they can make use of the general time tracking features.

[[/Images/landing-page-mockup.png]]
[[/Images/signup-screen-mockup.png]]

# Work Policies

As mentioned earlier, when someone on the team wants to make changes to the codebase they are expected to first branch off of the development branch, make their changes, and then create a pull request to merge their branch back into the development branch. The development branch will then be merged back into the master branch at the end of each sprint.

Our team is using Zenhub to manage the development flow and divide work among team members. Issues can be added and then assigned out to team members in this manner. Also, there are no current explicitly designated roles within our team. However, each individual member's area of expertise will be taken into account when determining who will work on what part of the project, and what issues will be assigned for each sprint.

# Testing

Although we believe testing is a very important part of development, we have decided to not write tests that aim for 100% code coverage or test every single feature or code addition in the application. This way we can save time and get more features completed in the limited time we have. We do plan to write tests for larger features to make sure we don’t have any large project-breaking changes when we merge new code into the codebase. This includes things like a test to make sure we can login and a test to make sure we can create a time entry. We plan to also do manual testing at the end of each sprint to confirm that the application is working as expected.

# Deliverables and Milestones

## Sprint 1
- Authentication and User Profiles
    - User Profile
        - Name
        - Email
- Professor account creation and link generation for users to join projects
- Tag project with semester
- Navigation
## Sprint 2
- Basic time entry capabilities
    - View Day by Day/Week by Week
- Create Timer for start/stop working
- Home Page
## Sprint 3
- Reporting
    - View hour break down
    - Create custom reports
    - View average hours
Weekly reports
## Sprint 4
- View Old Projects
    - Search by tag
- Archiving
- Discord integration
    - Start/Stop through discord bot/commands
## Sprint 5
- Additional features that may come up during development
- Documentation polishing and finalization
    - Put help documents on the site
- Final Testing / Bug Fixes
## Sprint 6
- Presentation and Product Submission

