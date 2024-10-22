# Iteration 3 plans

## Goals
The goal of the third iteration of A+ management is to rework the backend to use a common REST API in order to facilitate communication between
the frontend JavaScript and backend Django framework and finish developing the burndown chart. As well as finish implementing leftover features from the second iteration, namely event creation, updates, and task updates.

## Milestones
1. The backend can use the REST framework to send data to the frontend in a JSON format.
1. The calendar page can create and update events.
1. The task board page no longer reloads the page whenever a task is updated.
1. An account creation page is created and users can choose their roles, items are associated and show to their respective users.


## Features
1. The calendar can create and update events.
1. Whenever a task is moved between columns the tasks status is updated in the database.
1. The burndown chart displays data related (see vision and scope for more details) to its respective task board. 
1. Users can select an event or deadline to compare their velocity to.
1. A main login page where users can login using their google account.
1. When a user has logged in for the first time, they can choose their "role".
1. Items associated with users are only shown to the owner.

## Acceptance criteria
1. Students are only show their own data and data is not visible to other students.
1. The burndown chart shows accurate data and events/deadlines can be compared.
1. The calendar page correctly shows created events.
1. The task board page no longer reloads the page whenever a task is updated and the task status is saved to the database.