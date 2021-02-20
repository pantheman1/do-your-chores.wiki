# Features

## Hosting on Heroku
* Hosted on a live server

## Login, Sign Up, Logout, and guest/Demo Login
* Users can login, sign up, and logout
* Users can't use certain features without logging in
* User Features - 
  - CRUD Squads
  - CRUD Zones
  - CRUD Chores
* Demo users can access the site as a fully registered user

## Workers
* Workers are equivalent to Users in Asana
* Registered Workers can do all CRUD actions on ***Squads which they have created***, Zones, and Chores

## Squads
* Squads are groups of users (teams in Asana)
* Squads can be created by registered users and workers can be added to Squads on the Worker CRUD page

## Zones
* Zones are similar to projects in Asana and can be manipulated by registered users. 
* Zone creation will include a form to enter details about the zone:
  - name
  - location (Ex: kitchen, upstairs, bathrooms)
* Chores can be added to Zones after a Zone is created

## 5. Chore Status ---do I need this???
* Workers can mark Chores as 'Completed'
* Workers can mark Chores as 'Not Started'
* Workers can mark Chores as 'In-progress'

## Chores
* Chores are equivalent to tasks in Asana and can be manipulated by registered users.
* A Chore will be created inside of a Zone. The only required field is the name of the Chore. Once created, the Worker has the option to edit these fields:
  - due date
  - description
  - estimated time

## Production README
* Brief explanation of what the app is and does
* How to start a development environment
* Technologies used
* Link to live site
* Link to Wiki docs

## Bonus Features/Stretch Goals
* Allow Squads to have multiple Zones
* Only the User who has created the Squad, can edit that Squad????