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
* Where should the user be redirected after login?
  * [Personal profile page](https://github.com/zduvall/GoodTrees/wiki/User-Stories#view-user-page) `/users/:id(\\d+)` that will include personal “Forests”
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
4. **When** I try to navigate to any route on GoodTrees
    * **Then** I will be redirected to the `/login` route

**Given** that I am a logged-in user
1. **When** I refresh a page
    * **Then** I will still be logged in and stay on that page

## _Sign Up_
As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access GoodTrees**.

### Questions
* Will the user enter a username and an email address to signup?
  * User will enter a username and email address to signup.
* Will we confirm their password during signup?
  * User will confirm the password through a confirm password field.
* What route should we use for signup?
  * User will be directed to a signup form via `/sign-up` route
  * The form will use a method of `POST` with an action of `/sign-up`
* Where should the user be redirected after signup?
  * [Personal profile page](https://github.com/zduvall/GoodTrees/wiki/User-Stories#view-user-page) `/users/:id(\\d+)` that will include personal “Forests”
* Will we allow OAuth authentication via a third party?
  * Stretch Goal - yes but will be using sessions object in MVP
* What happens if the user with the username or email already exists?
  * Use express middleware to send error to a front end error display text field
* What happens if the user enters the wrong password confirmation?
  * Use express middleware to send error to a front end error display text field
* How will we protect from cross-site request forgery?
  * We will use the `csurf` package

### Acceptance Criteria
**Given** that I'm a logged-out user and
1.  **When** I'm on the `/login` route
    * **Then** there will be a login form with an "Climber email" field, a "password" field, a "confirm password" field, and a "Start Climbing" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password combination and press the "Start Climbing" button
    * **Then** at the top of the form, I will see a red message `Invalid climber inputs :( please try again`.
3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    * **Then** at the top of the form, I will see a red message `Invalid climber inputs :( please try again`.
4. **When** I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
    * **Then** I will be redirected to my user page at `/users/:id(\\d+)`.

## _Nav Bar_
As a **logged in user**, I want to **see a Nav Bar** at the top of the page, so I can **navigate between pages and logout**.

### Questions
  * What will the nav bar allow the user to do?
    * Navigate between pages and logout
  * Which pages will there be links to in the nav bar?
    * "My Forest" `/users/:id(\\d+)`, "Find Trees" `/trees/`, and as a stretch goal, "Highest Climber" `/users`
  * How will the links be made?
    * Using anchor tags with an href to the corresponding page.
  * How will the nav bar allow a user to logout?
    * Using an anchor tag with an `href` to `/logout`
  * When a user clicks the logout button, what page will they be redirected to?
    * First to `/logout` to handle the logout, and that route handler will redirect them to `/login`
  * How will the nav bar be created?
    * Using an unordered list in the layout file in our pug templates and other pug files will extend it.
  * Will there be anything else on the nav bar outside of the links?
    * Before the links, it will also say "Welcome to GoodTrees, `userName`!"

### Acceptance Criteria
**Given** that I am a **logged-in user**
1. **When** I click logout
    * **Then** I will be redirected via the href on the anchor tag to `/logout` and that route handler will log me out and redirect me to `/login`
2. **When** I click on "My Forest"
    * **Then** I will be redirected via the href on the anchor tag to `/users/:id(\\d+)` using their own `id`.
3. **When** I click on "Find trees"
    * **Then** I will be redirected via the href on the anchor tag to `/trees`
4. **When** I click on "Highest Climber"
    * **Then** I will be redirected to `/users`