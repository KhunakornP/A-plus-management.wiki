## Statement of Work

The project will produce a web application for students who are in need of time and productivity management tools that satisfies 
the requirements as specified in [[Requirements]]. The application will be portable and can be run on any operating system.

## Development Process
The development will use an iterative and incremental process. Each iteration has a length of 1 week and starts on Monday and ends on Sunday at 18:00. \
Before the start of an iteration on Sunday at around 20:00-21:00, the team will have a meeting and discuss the work to be done in the iteration. \
Additionally, brief 5-10 minutes daily meetings will be conducted around 8 pm to report issues and progress. \
A retrospective of the iteration will also be conducted at the end of each iteration. \
The code developed will follow the guideline as described in [[Coding Style Guide]]

## Workflow

Each iteration starts on Monday and ends on Sunday. 

- The workflow will follow [Github flow](https://docs.github.com/en/get-started/using-github/github-flow).
  - **Note that** branches will not be deleted after merging, this is for keeping proof of work.
- At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and updated. 
- A goal for the iteration and at least 1 milestone are defined and written in the Iteration Plan.
- Major work for the iteration is defined and recorded in the Iteration Plan.
- The application design is reviewed and revised (if needed) for new features to be added. 
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
- Tasks are defined and written in the Project Backlog on GitHub.
- Defects and other issues are recorded in a GitHub *Issue Tracker*.

## Technology and Tools
- GitHub wiki for use as an Information hub
- Github Project for backlog, task planning, and iteration task boards.
- Discord for communicating and conducting retrospectives.
- PyCharm and VS Code IDE for coding.
- Github Actions for code testing and code quality assurance.
- Other technologies as outlined in [[Requirements]].

## Timeline
The timeline is updated as concrete features and goals are agreed on during the iteration planning. \
Refactoring and cleaning is done on Sunday (or sooner depending on the work completed).  \
Work and features beyond <--CURRENT ITERATION--> are rough outlines and maybe subject to change.
|Iteration|Work and features|
|:-------:|-----------------|
|1|A domain diagram of the app is created and added to the wiki|
||Use cases for Important features are created and added to the wiki|
||Model classes based on the domain diagram are created|
||The app can display a task board which shows tasks|
||Tasks can be created by the user|
||A calendar for the calendar page is created|
||Tasks can be drag and drop into status boxes and their status is updated|
||Events for the calendar can be created|
||Multiple task boards can be created|
|2|rework and finish the calendar page|
||Write down more user stories in the wiki and google docs|
||Update models and associate them with User|
||Create a template page for the burndown chart|
||Learn a graphing library to show graphs such as matplotlib, seaborn, chart.js.etc |
||Implement user authentication using Google Oauth|
||Use django-allauth to integrate Google authentication to the application|
||Finish implementing the task board page's task update function|
|3|Update the task model to include time estimates and grouping|
||Implement the burndown chart|
||Make task board dynamically update task status without refreshing the page|
||Add event creation to the calendar page|
||Rework the back end to use Django REST API|
||Make Authenticated users only be shown data related to them|
|4|Initialize the A level calendar app|
||Write basic views and html to display the calendar page|
||Write validation for user inputs|
|5|Scrape data from mytcas|
||Write logic for calculating scores|
||Manage scrapped data and store it in a database|
||Create a dashboard for parents to view their children's work|
||Create an account setup page for users to choose their role|
||Create user templates for calculating scores using the data|
|6|Finish implementing logic for calculating user scores|
||Rework the burndown chart have other views such as week and month view|
||Implement profile page|
||Finish the parent dashboard page|
||Big refactoring of the code base|
||Deploy the site|
|7|Polish the code|
||Deploy the site|
|8||
||Participate in bug bounty|
||Fix reported issues|
||<--CURRENT ITERATION-->|
|future...||
||Fix reported issues|
