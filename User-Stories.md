# User Stories and Acceptance Criteria

## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
* Will the user enter a username or an email address to login?
  * User will login via username or email, and password
* What routes should we use for login?
  * User will login via `/` homepage or the `/users` route-----------------------------------------------------------
* Where should the user be redirected after login?
  * User will be redirected to the ‘/’ homepage
* Will we allow OAuth authentication via a third party?
  * Not yet -- maybe in a future story.
* What happens if the user doesn't exist yet?
  * Users will be redirected to the login/sign-up page to create an account and interact with the site.
* What happens if the user enters the wrong password?
  * Display the message Invalid Login.
* Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story.
* Should logging in use session-based or use token-based authentication?
  * We will use token based authentication.

### Acceptance Criteria
* When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a message indicating an invalid Login.
* When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a message indicating an invalid email.
* When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be directed to the home '/' page.

## Logout

As an authorized user, I want to be able to log out of the website by clicking a button in order to end my current session.

### Questions
* Where will the user who logs out be redirected?
  * A logged out user will be redirected to `/` homepage.
* How will the user know they are logged out after clicking the logout button?
  * The user will be redirected to the login/signup page

### Acceptance Criteria

* Given that I'm a logged-out user and
  * When I'm on the `/` route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.

## Signup

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access the website.

### Questions
* What features are accessible to a user who is not logged in?
  * The user will have access to view the site but will be blocked from posting, voting, or using profile features. 
* Will the user enter a username and an email address to signup?
  * Yes, the user will enter both. 
* Will we confirm their password during sign up?
  * Yes, their passwords will need to match
* What routes should we use for signup?
  * The route `/` will act as the sign up page
* Where should the user be redirected after signup?
  * The user will be redirected to `/` the homepage
* Will we allow OAuth authentication via a third party?
  * No, authentication will be made via the site and not using a third party.
* What happens if the user with the username or email already exists?
  * Due to the unique constraint, the user will be given a message explaining the username or email is already in use
* What happens if the user enters the wrong password confirmation?
  * The user will be prompted a message explaining the passwords do not match

### Acceptance Criteria
* Given that I'm a user who has not yet signed up and
  * When I'm on the `/` route
  * Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
* When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a message “User with that email or username already exists”.
* When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to the homepage at the `/` route.
* Given that I am a user that just signed up
  * When I refresh the homepage at the `/` route
  * Then I will still be logged in

## Demo User

As a first-time user, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access the site without having to go through the trouble of creating a new account.

### Questions
* What will the Demo User be able to access?
  * The home page for the Demo User will include a sign up form in the top of the body.--------------------------------------------
  * The demo user will have full access to all site functionality.
### Acceptance Criteria
* Given that I am a Demo user who has yet to sign up and
  * When I’m on the `/demo` Home route-----------------------------------------------------------
  * Then there will be a home page similar to that of a logged in user.
* When the Demo user tries to interact with the site
  * Then the site will function as it would with a fully registered user.

## Workers

As a logged-in Worker I want to see my Squad, my Zones, and my Chores. 

### Questions
* Where will the Worker view their Squad?
  * The Worker's Squad will be accessible on the Worker's profile page.
* What does the Squad display?
  * The Squad displays the
    * Name of the Squad
    * Zone which is associated with the Squad
    * Description of the Squad 
* Where will the Worker view their Zones?
  * The Worker's Zone will be accessible on the Worker's profile page.-------------------------------
* What does the Zone display?
  * The Zone displays the
    * Name of the Zone
    * A list of Chores which are associated with the Zone
    * Description of the Zone
* Where will the Worker view their Chores?
  * The Worker's list of Chores will be accessible on the Zone page.
* What does a Chore display?
  * A Chore has a simple view and a detailed view. 
    * The simple view displays the:
      * Name of the Chore
  * The detailed view displays the:
    * Name of the Chore
    * Zone with which the Chore is associated
    * Description of the Chore
    * Estimated time to complete
    * Due date
    * A button which will toggle the Chore as 'Complete' or 'Incomplete' 

### Acceptance Criteria
* Given that I’m a logged-in user and
  * When I’m on the `/users/profile` route -------------------------------------------------
  * Then I can click on my Zones to view my Chores for that Zone.

## Creating Squads, Zones, and Chores

As a logged in user I want to be able to create new Squads, Zones, and Chores so that I can collaborate on, organize, and keep track of any outstanding Chores that need to be done.

### Questions

user specific - 
zone with a url of /squad_id
chore url of /squad_id/zone_id/chore_id

* How will I create a new Squad?
  * Navigate to `/create/squads/:userId`
  * Navigate to `/create/zones` --- `/squadId/zone` to view zone associated with squad
  * Navigate to `/zoneId/chores/choreId`
  * The form will be located in the `/create/Stamps/:id(\\d+)` page
  * Registered users will be able to click a “Create Stamp” button on the nav bar of any page which will redirect them to `/create-Stamps/:id(\\d+)` page
  * When unregistered users click on the Create Stamp button, they will be redirected to the home page and alerted to sign in?
* What fields will be shown in the “Create Stamp” form?
  * Country, dates of vacation, Price, Occupancy, Detailed Location, Description, Rating, and Visited Status
* What happens if the user enters invalid inputs and clicks the submit button?
  * An error message of “Invalid input” will pop up around each invalid box or
  * All valid inputs will persist despite errors after the submit button is clicked
* What will happen when the user hits the submit button after entering valid inputs?
  * The user will be redirected to the `/Stamp` page where they will view the detailed view of the newly created Stamp
  * The user will see an alert message: “Your Stamp was successfully created!”
* What happens if the user tries to enter a duplicate entry
  * Duplicate entries will be allowed for now

### Acceptance Criteria

* Given I am a registered in user and 
  * When I’m on the `/create/Stamp` page
  * Then I will see a form where I can fill out the create a Stamp form
* When I click submit after correctly filling out the form
  * Then I will see a message telling me I have successfully created a Stamp

## Profile Page

As a logged in user I will be able to view my Stamps, my comments, and Stamps I marked as “want to visit”. I will also have a link to create a new Stamp.

### Questions
* What will happen when an unauthorized user logs in or signs up?
  * They will be redirected to `/user/:id` the users profile page.
* Will this page include personal messages or alerts?
  * Not yet, but maybe in future story
* What route will the profile page use?
  * The profile page will be on the `/user/:id` route.
* Where will you be able to navigate to the Profile Page from?
  * A logged in user will be able to navigate to the Profile Page after submitting a log in/sign up form.
  * A logged in user will have a link to their profile in the navigation bar to view their Stamps, personal messages, rating, and status.

### Acceptance Criteria
* Given the user is logged in
  * When the user submits their form
  * Then the user will be redirected to the `/users/:id` profile page route.
* Given the user is unauthorized
  * When the user navigates to the website
  * Then the user will not see a ‘view my profile’ link
* Given the user is logged in
  * When the user navigates to their profile page
  * Then they are able to see their passport

## Home Page

As a user visiting the site, I want to have a generic layout with the ability to navigate the site.

### Questions
* What will happen when you visit the home page as a logged in user?
  * As a logged in user I want to be able to see Stamps that are suggested from the site.
* Will the home page be viewable by an unauthorized user?
  * Yes, an unauthorized user will be able to navigate to the home page without being prompted to sign up.
* Will an unauthorized user be able to click on a Stamp?
  * An unauthorized user will have a floated sign up form with homepage set to blur.
* What will happen when a logged in user clicks on a Stamp?
  * User will be redirected to `/Stamp/:id`


### Acceptance Criteria
* When visiting the home page as a logged in user
  * Then I will not be prompted to log in after clicking any link.
* When visiting the home page as an unauthorized user
  * Then the home page will appear the same, except most links will prompt the user to sign up or log in.
* Given the user is an unauthorized user
  * When trying to access a Stamps detail page
  * Then the user will be prompted to log in or sign up



## Stamp Status

As a logged-in user I want to be able to select a dropdown so that I can mark a Stamp as "visited", "want to visit", or “Near By."

### Questions
* Where will the dropdown be available for a user?
  * On the creation page and on the detailed view of Stamp `/Stamps/:id(\\d+`
* How would our app handle updating the database?
  * Changing the value to “visited”, “want to visited”, “near by”
  * Will have a status table joined to the Stamp table
* Will users be able to change the visited Stamps from the home page?
  * No, marking Stamps will only be available in the detailed and Stamp creation view of a specific Stamp at first
* Will users be able to change their Stamp’s status on the passport page?
  * No, you can only change it by clicking on their Stamp to get to the detailed view of the Stamp where the drop down will be available.


### Acceptance Criteria
* Given I am a logged-in user
  * When I select the “visited” dropdown
  * Then the Passport App will use AJAX to update the Stamp status button by changing the color and the Stamp status to “visited”
* When I select the “will visit” dropdown
  * Then the Passport App will use AJAX to update the Stamp status by changing the color and the text to “want to visit”
* When I select the “local” dropdown
  * Then the Passport App will use AJAX to update the Stamp status by changing the color and the text to “local”
