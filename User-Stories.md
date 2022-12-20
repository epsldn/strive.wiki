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
  * Routes: `/activities/create`

### Viewing Activities

* As a logged in user, I should be able to see activities done by me or athletes of my group
  * When I'm on the `/` page:
    * I can view the ten most recently posted Activities by my friends or group.
    * So that I can read and interact with the accomplishments of athletes in my circles.
  * When I'm on `/athletes/:athleteId`
    * I can view the ten most recent activities by that user

* As a logged in user I should be able to checkout activities posts along with their related likes and comments.
  * When I'm on the `/activities/:id` page:
    * I can checkout the activity, all the activity information, activity comments, and likes.
      * I should also be comment/ like the post

### Updating Activities

* As a logged in user, I want to be able to update my own activity just in case I did something wrong. I should not be able to update it if the time difference is greater than 24 hours as that could be viewed as gaming the system.
  * When I'm on the `/`, `/activities/:id`, or `/athletes/:id/activities` pages:
    * I can click a pencil icon to make permanent changes to activity I have posted.
      * so I can fix any errors I might have made after my activity.
      * Logged in users should be able to update the amount of hearts my comment has.

### Deleting Activities

* As a logged in user, I should be able to delete my previous activity records
  * When I'm on the `/`, `/activities/:id`, or `/athletes/:id/activities` pages:
    * I can click a trashcan icon to permanently delete an activity I have posted.

## Activity Comments

* As a logged in user, I should be able to comment under my own, or other users activities.
  * Commenting should be a straight forward process, making it clear if there are any errors with my comment submission.

* As a logged in user, I should be able to view activities from people in my circles
  * I should be able to view the two most loved comments in `/`. 
  * I should be able to checkout all comments in `activities/:activityId`

* As a logged in user, I should be able to edit my posts in either `/` or `/activities/:activityId`
  * No one should be able to edit my posts but me.

* As a logged in user, I should be able to delete my own comments.
  * No one should be able to delete my comments except for me or the post owner.

## Groups

* As a logged in user, I should be able to create a group at `/groups/create` so that other users interested in the same activities I am can join.
  * This should be done with an easy to use form that makes it clear if there are errors with my input.
  * Any logged in user should be able to join my group

* As a logged in user, I should be able to edit any information including images for my group.
  * Updating my group details shouldn't make me input every form detail over from scratch, previous information should still be there.

* As a logged in user, I should be able to delete any group that I own, or join any group that I am part in `/athletes/:athleteId/groups/
  * Only the group owner should be able to delete a group
  * Only the group owner and myself should be able to remove me from the group.

## Followers

* As a logged in user, I should be able to follow anyone that I want my navigating to their athlete page at `/athletes/:athleteid` and hitting the follow button.

* As a logged in user, I should be able to view a list of people who are me following in `/athletes/:athleteid/followers`
   * I should be able to do this for other athletes as well.

* As a logged in user, I should be able to see a list of people who I follow in `/athletes/:athleteid/following`
   * I should be able to do this for other athletes as well.

* As a logged in user, I should be able to unfollow anyone I was previously following.

## Search

* As a logged in user, I should be able to search for a specific athlete, group or activity in a search bar. 
   * I should be able to select which i am looking for with a drop down menu next to the search bar.
   * This feature should be able to be accessed from any page as the search bar should be in the navbar.

* As a logged in user, I should be able to view the results at `/search/results/` in a presentable list with all the results.

