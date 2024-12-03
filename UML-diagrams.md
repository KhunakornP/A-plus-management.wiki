## Domain Model
This page contains all versions of UML diagrams related to A+ management. \
The link to the live files are here: 
- [Link to domain diagram](https://lucid.app/lucidchart/9c8a2093-4b11-480c-9d8a-89ad2c1d769c/edit?viewport_loc=-1617%2C-851%2C2219%2C1041%2C0_0&invitationId=inv_0153573b-e779-4f27-8aa8-85507d41306f) 
- [Link to class diagram](https://lucid.app/lucidchart/761655b5-4c1e-4a4d-b7c1-7331e5012148/edit?viewport_loc=-2227%2C-895%2C3231%2C1641%2C0_0&invitationId=inv_10b4f406-48ef-4ee7-bc95-f6b7114ecefc)

(Due to Lucidchart limitations only the most recent versions are available)
## Legacy models
### Initial domain model
![Initial Model](https://github.com/user-attachments/assets/0d8896f5-7707-4806-b4ce-f543e22c4bc2) \
Tasks belong to a Task board. Each task board can have many tasks but each task belongs to only 1 task board
<br>
### Iteration 1 models<br>
<h4>Iteration 1 domain diagram</h4>
<br>


<img src=https://github.com/user-attachments/assets/4f90c21d-d217-495c-83bc-595b023f9789 width="850"><br>
<h4>Iteration 1 class diagram</h4>
<img src=https://github.com/user-attachments/assets/7541c259-7007-49c1-96fb-0463262d863e width="850"><br>
Tasks belong to a Task board. Each task board can have many tasks but each task belongs to only 1 task board.<br>
The Calendar aggregates all tasks and displays them by their end date. The Calendar can also have many events. There is only 1 Calendar page.
<br>

### Iteration 3 models<br>
<h4>Iteration 3 class diagram</h4>
<img src=https://github.com/user-attachments/assets/77172432-6897-4695-9412-e75480eaec28 width="950"><br>
Each User has information associated with them. Every User is a Student by default and has related StudentInfo.<br>
Each EstimateHistory object represents the total estimated hours left at the end of each day on each taskboard.
The burndown chart uses these objects to compute the velocity of each taskboard.

