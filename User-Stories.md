# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.

## Notes

### Create Notes

* As a logged in user, I want to be able to post new Notes.
  * When I'm on the `/new-note` page:
    * I can write and submit a new Note.

### Viewing Notes

* As a logged in user, I want to be able to view all notes I have made or a selection of notes I have made based on their notebook.
  * When I'm on the `/notes` page:
    * I can view ten of my most recently created notes.

* As a logged in user, I want to be able to view a specific note and any tasks associated with it
  * When I'm on the `/notes/:id` page:
    * I can view the note I posted along with any tasks we have added to it.

### Updating Notes

* As a logged in user, I want to be able to edit my notes by clicking an Edit button associated with the note anywhere that note appears.
  * When I'm on the `/notes` or `/notes/:id` pages:
    * I can click "Edit" to make permanent changes to the note I have posted.
      * So that I can fix any errors I make in my notes.

### Deleting Notes

* As a logged in user, I want to be able to delete my notes by clicking a Delete button associated with the note anywhere that note appears.
  * When I'm on the `/notes` or `/notes/:id` pages:
    * "Deleting" a note will send it to the trash folder, where you will be able to permanently delete the note after a confirmation or will be automatically deleted after 30 days.

## Tasks

### Create Tasks

* As a logged in user, I want to be able to post new tasks.
    * When I'm on the `/new-task` page:
        * I can write and submit a new task

### Viewing Tasks

* As a logged in user, I want to be able to view the tasks I have posted.
    * When I'm on the `/tasks` or `/tasks/:id` page:
        * I can view a list of tasks or a specific task that I have posted

### Deleting Tasks

* As a logged in user, I want to be able to delete my task by clicking a Delete button associated with the task anywhere that task appears:
    * When I'm on the `/tasks` or `/tasks/:id` page:
        * I can click "Delete" to delete a task I have posted.
