# User Stories

## User Story 1: Login

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

* User will login via email and password.
* User will login via `/login` route.
* User will be redirected to the `/` homepage.
* If the user doesn't exist yet, display the message `Invalid Login`.
* If the user enters the wrong password, display the message `Invalid Login`.

### Acceptance criteria

1. **Given** that I'm a logged-out user and
* **When** I'm on the `/login` roue
* **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
* **Then** at the top of the form, I will see a red message `Invalid Login: Please try again.`

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
* **Then** at he top of the form, I will see a red message `Invalid Login: Please try again.`

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
* **Then** I will be redirected to the homepage at the `/` route.

5. **Given** that I am a logged-in user
* **When** I refresh the homepage at the `/` route
* **Then** I will still be logged in

6. **Given** that I am a logged-out user
* **When** I try to navigate to the homepage at the `/` route
* **Then** I will be redirected to the `/login` route


***

### User Story 2: Sign Up

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access this awesome website**.

