# User Stories
* [Login](https://github.com/V3RS/skybnb/wiki/)
* [Sign Up](https://github.com/zduvall/skybnb/wiki/)
* [Nav Bar](https://github.com/zduvall/skybnb/wiki/)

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
