# User Stories

## Athletes

### Sign Up

* As a recently motivated athlete, I'd like to create an account to track my fitness activities.
  * When I'm on the `/signup` page:
    * I should be able to have sign up easily with clear errors.
    * The website should log me in once I have signed up.
  * When I enter invalid data on the sign-up form:
    * The website should highlight the problem areas for me to easily see.
    * Should not have me redo the entire form.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I should be able to log in with my email or username and password.
    * I would like the website to log me in if the right credentials were submitted.
  * When I enter invalid data on the log-up form:
    * I should be made aware of any issues such as an incorrectly formatted email.
    * I should be made aware if my credentials fail.

### Demo User

* I should be able to demo the site if I am curious as to what the experience will be like without having to give up personal information creating a site. 

### Update Info: 

* I should be able to update things like my bio, and location when I go to `/athletes/:userId`

### Log Out

* I should be able to log out of my account with an easy to access button. Data should not be lost and I should be taken back to the app's home page.
  * Routes: /athletes

## Activities

### Create Activity

* As a logged in user, I should be able to enter an activity I just completed with a simple form.
  * Form errors should be clear, as well as which field I am currently filling out.
  * Routes: /activities

### Viewing Activities

* As a logged in user, I should be able to see activities done by me or athletes of my group
  * When I'm on the `/` page:
    * I can view the ten most recently posted Activities by my friends or group.
    * So that I can read and interact with the accomplishments of athletes in my circles.

* As a logged in user I should be able to checkout activities posts along with their related likes and comments.
  * When I'm on the `/activities/:id` page:
    * I can checkout the activity, all the activity information, activity comments, and likes.
      * I should also be comment/ like the post

### Updating Activities

* As a logged in user, I want to be able to update my own activity just in case I did something wrong. I should not be able to update it if the time difference is greater than 24 hours as that could be viewed as gaming the system.
  * When I'm on the `/`, `/activities/:id`, or `/athletes/:id/activities` pages:
    * I can click a pencil icon to make permanent changes to activity I have posted.
      * so I can fix any errors I might have made after my activity.

### Deleting Activities

* As a logged in user, I should be able to delete my previous activity records
  * When I'm on the `/`, `/activities/:id`, or `/athletes/:id/activities` pages:
    * I can click a trashcan icon to permanently delete an activity I have posted.
