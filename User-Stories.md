# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the signup modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me when my credentials are invalid.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Projects

### Create projects

* As a logged in user, I want to be able to create a new project.
  * When I'm on the `/new-project` page:
    * I can create and submit a new project through a easy to use form.
      * I can choose a title for my project.
      * I can set a description for the project.
      * I can choose to add team members to the project.

      

### Viewing Projects

* As a logged in user I want to be able to view a list of all of my current projects.
  * When I'm on the `/projects` page:
    * I can view all the projects.
      * I can filter the projects by those I manage and those I am a team member of.

* As a logged in  I want to be able to view a specific Project and its associated workflow board(s) and bug tracker.
  * When I'm on the `/projects/:id` page:
    * I can view the workflow board with the tasks in the columns updating in real time
      * So that I can stay updated on tasks and interact with other team members for better collaboration.

### Updating Projects

* As a logged in user, I want to be able to edit my Projects by clicking an Edit button associated with the Project in the actual project or on the list of projects.
  * When I'm on the `/projects`, `/projects/:id`, or `/projects/:id/team` pages:
    * I can click "Edit" to make permanent changes to the description or title.


### Deleting Projects

* As a logged in user, I want to be able to delete my Projects by clicking a Delete button associated with the Project in a settings menu on the project display.
  * When I delete a project I would like a confirmation warning to let me know all information associated with this project will be removed.
  * Only the Project owner can delete the project.

## Workflow boards

### Create Board

* As a logged in user who owns a project, I want to be able to create a new workflow board.
  * When I'm on the `/new-board` page:
    * I can create and submit a new board through a easy to use form.
      * I can choose a title for my Board.
      * I can set the column categories for my board.
      * I can add multiple boards to split the workflow focus for different areas of the project.

      

### Viewing boards

* As a logged in user I want to be able to view a list of all boards inside a project in a side navigation bar on the project view page.
  * When I'm on the `/board` page:
    * I can see the workflow columns associated with that board and with the current tasks in each category.
      * I can see real time changes as a task gets moved between columns.

### Updating Boards

* As a logged in user, I want to be able to edit my the workflow columns on my board with an edit button on the associated board.
    * I can move the tasks from one column to the next as I progress in my work flow.


### Deleting Boards

* As a logged in user who owns a project, I want to be able to delete my board by clicking a delete button from a settings menu associated with the board in the nav bar.
  * When I delete a board I would like a confirmation warning to let me know all information associated with this board will be removed.
  * Only the Project owner can delete a board.