# User Stories
## _Login_
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.
 
### Questions
* How will a user login?
  * User will login via email and password
* What routes should we use for login?
  * User will be directed to a login form via `/login` route
  * The form will use a method of `POST` with an action of `/login`
* Will we allow OAuth authentication via a third party?
  * Not yet -- maybe in a future story
* What happens if the user doesn't exist/enters bad credentials?
  * Display the message "Invalid climber credentials :( Please try again."
* Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story
* Should logging in use session-based or use token-based authentication?
  * We will use session-based auth
* How will we protect from cross-site request forgery?
  * We will use the `csurf` package
 
### Acceptance Criteria
**Given** that I'm a logged-out user and
1. **When** I'm on the `/login` route
    * **Then** there will be a login form with an email and password field and a "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and the "Login" button
    * **Then** at the top of the form, I will see a red message "Invalid climber credentials :( Please try again."
3. **When** I try to fill out the form with a valid email and password and press the "Login" button
    * **Then** I will be redirected to my profile page at `/users/:id(\\d+)` route.
4. **When** I try to navigate to any route on skybnb
    * **Then** I will be redirected to the `/login` route
 
**Given** that I am a logged-in user
1. **When** I refresh a page
    * **Then** I will still be logged in and stay on that page

## _Logout_

As an authorized user, I want to be able to log out of the website by clicking a button in order to end my current session.

### Questions
* Where will the user who logs out be redirected?
  * A logged out user will be redirected to `/` homepage.
* When will the user be able to access website features?
  * As soon as the user either logs in or registers.
* How will the user know they are logged out after clicking the logout button?
  * The homepage will display a login button and contribution features will be disabled. 

### Acceptance Criteria

* Given that I'm a logged-out user and
  * When I'm on the `/` route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.

## _Signup_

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

## _Demo_ _User_

As a first-time user who just wants to demo Passports, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Passports without having to go through the trouble of creating a new account.

### Questions
* What will the home page of the Demo User include?
  * The home page for the Demo User will include a sign up form in the top of the body.
  * It will also display a generic layout
* What will a generic layout render as far as content?
  * This will include a stack of images of possible Stamps to add.
### Acceptance Criteria
* Given that I am a Demo user who has yet to sign up and
  * When I’m on the `/demo` Home route
  * Then there will be a home page similar to that of a logged in user.
* When the Demo user tries to create a stamp
  * Then stamps will be added to database


## _Navigation_ _Bar_

As a user regardless of registered status, I want to be able to access the Nav Bar so I can route to different pages on the website. 

### Questions
* Will the registered user navbar be consistent across all pages?
  * Yes, all pages will have the same navbar for registered users with a sign out button
* Will the unregistered user navbar be consistent across all pages?
  * Yes, all pages will have the same navbar for unregistered users without the sign out button
* What will be displayed on nav bar for registered users?
    * A button to take the user to the home page (logo)
    * A button to take a registered user to their profile page
    * A button to take a registered user to create a stamp form
    * A button to logout a registered user 

### Acceptance Criteria
* Given that I am a registered user and
  * When I am on any page,
  * Then I can access the same navbar features as when I am on the `/` route homepage
* Given that I am an unregistered user and
  * When I am on any page,
  * Then I can access the same unregistered user navbar features as when I am on the `/` route homepage

## _Spots_

As an unauthorized user, or authorized user, I want to be able to view and compare spots.

### Questions
* What does a spot display?
  * Title
  * Location
  * Pictures
  * Description
  * How many beds
  * Price
  * Map
  * Dates of availability
  * Amenities
  * Host
  * Reviews
  * Booking form
* Will the spot page display differently for authorized and unauthorized users?
  * Yes but it will open up a modal to log in if you're unauthorized when you try to book a spot.
* What routes will be used to display a spot?
  * /spots/:id
* Will the spots be listed on the landing page?
  * A curated list of popular spots will display on the landing page.

### Acceptance Criteria
* Given that I'm an authorized user
  * I will be able to navigate to /spots/:id 
  * and see the full page and be able to book a spot.
* Given that I'm not an authorized user
  * I will be able to navigate to /spots/:id 
  * and see the full page and NOT be able to book a spot.

## _Booking_ _A_ _Spot_
	
As an authorized user I will be able to book a spot and have it show up in my accounts bookings page.

### Questions
* What happens when a user books a spot?
  * The spot will become blacked out in the calendar and it will show up in that users booking page.
* How does a user book a spot?
  * The user can book a spot through the booking form on a specific spots page.
* What happens if a user tries to book a spot with dates that are already booked?
  * Those dates should be blacked out on the date picker.
* Can a user book multiple spots for the same date?
  * Yes.
* What happens what an unauthorized user tries to book a spot?
  * Will open up a modal to log in if you're unauthorized when you try to book a spot.
* Can a user delete their booking?
  * Yes, as long as they try to delete it before the start date.
* Can a user edit a booking?
  * Yes, as long as they try to delete it before the start date.


### Acceptance Criteria
* Given that I'm an authorized user
  * I will see available dates for a spot before trying to book it.
  * I will be able to books a spot at  /spots/:id 
  * and see confirmation of a successful booking.
  * I will be able to delete a created booking
  * And see a confirmation of that deletion.
* Given that I'm not an authorized user
  * I will be directed to login or create an account if I try to book a spot.

## _Reviews_

As a logged in user I want to be able to leave reviews for spots I have already stayed at.

### Questions
* How would I be able to leave a review?
  * Through the review form on your account page.
* Where will reviews display?
  * Underneath the spot on a specific spots page.
* How can I edit/delete a previous review that I have left.
  * By finding the review on your account page and clicking edit/delete

### Acceptance Criteria
* Given that I’m an authorized user
  * I will see spots that I have stayed at 
  * And leave a review, or delete/edit it
  * I will see reviews for a spot on that spot’s page
* Given that I’m not an authorized user
  * I will see reviews for a spot on that spot’s page
  * I will not be able to leave a review.


## _Spot_ _Search_

As an authorized or unauthorized user, I will be able to search for spots based on location and dates

### Questions
* What is a search based on?
  * Search will be based on location and dates required.
* What will search return?
  * Search will return a list of spots meeting the criteria
* How will I select dates for a search?
  * You will pick start and end dates from a calendar dropdown. 
* Where will be the search bar be displayed?
  * At the top of landing page and when looking at the searched page and on the spot page

### Acceptance Criteria
* Given that I’m an authorized user
  * I will be able to search for spots based on location and dates
* Given that I’m not an authorized user
  * I will be able to search for spots based on location and dates
