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
    * I would like the website to log me in upon successful completion of the log-in form.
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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## tasks

### Create tasks

* As a logged in user, I want to be able to create new tasks.
  * When I'm on the `/new-task` page:
    * I can create and list a new task.
      * So that I can record and track my tasks on Retreat.

### View tasks

* As a logged in or logged out user, I want to be able to view a selection of the suggested Retreat tasks.
  * When I'm on the `/tasks` page:
    * I can view all tasks in order of most recent to least recent.


### Updating tasks

* As a logged in user, I want to be able to edit my tasks by clicking task icon .
  * When I'm on the `/tasks/<int:id>` pages:
    * I can click "Edit" to make permanent changes to tasks I have created.
      * So that I can fix any errors I make in my tasks.

### Deleting tasks

* As a logged in user, I want to be able to delete my tasks by clicking a Delete button associated with the task anywhere that task appears.
  * When I'm on the `/tasks/<int:id>` or pages:
    * I can click "Delete" to permanently delete a task I have created.
      * So that when I realize I shouldn't have created a task, or decide to remove it from the Retreat website, I can easily remove it.
      * I should expect a confirmation modal before my task is permanently deleted.


## categories

### Create categories

* As a logged in user, I want to be able to create new categories.
  * When I'm on the `/new-task` page:
    * I can create and list a new task.
      * So that I can record and track my categories on Retreat.

### View categories

* As a logged in or logged out user, I want to be able to view a selection of the suggested Retreat categories.
  * When I'm on the `/categories` page:
    * I can view all categories in order of most recent to least recent.


### Updating categories

* As a logged in user, I want to be able to edit my categories by clicking task icon .
  * When I'm on the `/categories/<int:id>` pages:
    * I can click "Edit" to make permanent changes to categories I have created.
      * So that I can fix any errors I make in my categories.

### Deleting categories

* As a logged in user, I want to be able to delete my categories by clicking a Delete button associated with the task anywhere that task appears.
  * When I'm on the `/categories/<int:id>` or pages:
    * I can click "Delete" to permanently delete a task I have created.
      * So that when I realize I shouldn't have created a task, or decide to remove it from the Retreat website, I can easily remove it.
      * I should expect a confirmation modal before my task is permanently deleted.


## checkins

### Create checkins

* As a logged in user, I want to be able to checkin daily.
  * When I’m on the `/task/<int:id>` page:
    * I can checkin a task.
      * So that I can track and reflect if the task is done for the day.

### Viewing checkins

* As a logged in user, I want to be able to view a specific task’s total checkins.
  * When I’m on the `/task/<int:id>` page:
    * I can view status of the checkin task.
      * So that I can see what mood I am today and if the task is done for the day.
* As a logged in user, I want to be able to view a selection of my checkin tasks.
  * When I’m on the `/user/<int:id>/checkins` page:
    * I can view all my checkin tasks.
      * So that I can see all the checkin task that I had checkin before.

### Updating checkins

* As a logged in user, I want to be able to remove tasks from my checkins list by clicking task icon again(colorful->grayed out).
  * When I’m on the `/user/<int:id>/checkins` page:
    * I can click task icon again checkins will not be in the checkin list for the day.
      * So that when I decide task is not done for the day, I can update it.
