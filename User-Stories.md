## Users

### Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my credential and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the`/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the main page.

***

### Pins

* As a logged in user, I want to be able to create new Pins for others to view.
  * this should include the picture and title and optional description

* As a logged in user, I want to be able to view others pins they created by navigating to the homepage of a logged in user

* As a logged in user, I want to be able to edit my pins by a simple button
  * this should populate the current info which I can then replace with the updated info

* As a logged in user, I want to be able to delete my pins that I have created
  * Before I delete it I want a modal to pop up to ensure I wanted to proceed with this option


***

### Boards

* As a logged in user I want to be able to create boards that show up on my profile page once created
  * Once created I want to be redirected to the newly created board

* As a logged in user I want to be able to view my boards on my profile

* As a logged in user I want to be able to update my board
  * when I update the board I want the current info to be populated and then I can be able to replace whatever field I like 

* As a logged in user I want to be able to delete my board
  * doing this means it wont be on the browse page either or anyone's board


***

### Comments

* As a logged in user I want to be able to create a comment under a specific pin
  * The comment should now show up to everyone wherever the pin is at.
  * I want to be able to leave multiple comments if I feel the need to

* As a logged in user I want to be able to view mine and others comments that were left under a pin.

* As a logged in user I want to be able to update my comment in case I had a typo error

* As a logged in user I want to be able to delete my comment from a pin that I had commented on before


***

### Followers (Toggle)

* As a logged in user I want to be able to follow others by a simple press of a button

* As a logged in user I want to be able to unfollow others in case I get tired of them, all by a press of a button
