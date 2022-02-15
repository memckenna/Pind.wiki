A list of user stories and acceptance criteria for each user story.

## Account Login and Sign Up
* Signup: As an unregistered/unauthorized user, I want to be able to sign up for the site homepage.
   * On the /signup page:
      * I would like to enter my email, password, and age to sign up.
      * I would like to automatically get logged in after sign up and be redirected to the Pinterest 
        Feed Page
        * So I can seamlessly access the site’s functionality.
   * If I enter invalid sign up info:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the 
        form with my valid entries (except my password).
        * So I can try again without needing to refill form data.

* Account Log In: As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the /login page:
      * I would like to be able to enter my email and password to log in.
      * I would like to be logged in automatically upon successful completion of the login form and be 
        redirected to the Feed Page.
        * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the login form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the 
        form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

* Account Log Out: As a logged in user, I want to log out via an easy to find log out button on the profile dropdown on the navigation bar.
   * While on any page of the site:
     * I would like to be able to log out of my account and be redirected to a splash page.
       * So that I can easily log out to keep my information secure.

* Authenticated Users: If I am already authenticated and logged in, if I navigate to the root of the site, I will automatically get redirected to /dashboard(maybe feed)/.
   * If I am not authenticated already, I will be redirected to a page that asks me to log in or sign 
     up.


## User Profile
* CREATE: After successfully signing up, my profile page will be created.
* READ: On the profile page, I will be able to view the profile details (profile picture, name, username, followers/following) and the boards that I have created. I will also be able to access other users profiles.
* UPDATE: On the profile page, I will be able to edit my profile by clicking the Edit Profile button where I can update account details (photo?, first and last name, about, and username).


## Boards
* CREATE: As a logged in user, I want to be able to create a board by looking either lookin for the plus button on my user profile page or while creating a pin.
  * On the create/add modal:
     * I can add a name/title for my board.
  * After creating the board, I want to see the board appear on my user profile to confirm that it has been created.

* READ: As a logged in user, I will be able to view all the boards that I have created. Also, I will be able to access other user's profiles to view boards that other users have created.
  * While on a profile page:
     * I will be able to see all the boards that have been created.
     * I can click on a board to see all the pins that have been saved to that board

* UPDATE: As a logged in user I will be able to edit a board that I created:
  * When I am on my own user profile:
     * I can click on the edit button for the board to edit the name/title.
     * I can hover over a board and and click the edit button
  * When on a single board page:
     * I can edit the board by selecting the edit button from the dropdown at the top of the page.
* DELETE: As a logged in user, I will be able to delete a board that I created.
  * When I am on the edit board modal: 
     * I can delete the board by selected the delete button at the bottom of the modal.


## Pins
* CREATE: As a logged in user, I can click the plus button on the bottom right corner to create a new pin by uploading a photo, adding a title, description, connect it to a board and add an optional source link
  * On the create/add pin page/modal:
    * I can drag a picture/upload a photo URL and be able to add a title, description, and a link to the pin.
  * After creating the pin, I want to see that pin appear on the top of the feed page / user profile page to see that it has been created.

* READ: As a logged in user, I want to be able to view other peoples pins that I follow as well as pins that are recommended and be able to continuously scroll down until my feed ends.
  * On profile page:
    * I can view all the pins that I have created/saved or that other users have created/saved.
  * On feedpage:
    * I can view all the pins that other users have created.
  * While on a single pin:
    * I will be able to see the pin details page displaying the title, description, picture, and source_url.

* UPDATE: As a logged in user, I want to be able to edit a pin that I have created.
  * On my profile page:
    * I will be able to update the pin by clicking on the pin detail page and selecting the edit button to edit the details.

* DELETE: As a logged in user, I want to be able to delete a pin that I have created.
  * On the edit pin modal:
    * I can select the delete button to delete the pin.


## Feed/Dashboard
* READ: On the feed/dashboard page, I can view all the pins that other users have created along with pins of users that I follow and be able to continuously scroll down until my feed ends.


## Follows
* CREATE: On the pin detail modal and on other users profile page, I can follow or unfollow a user's profile.
* READ: On my profile page, I can view all the people that I am following as well as all the people that are following me. Additionally, I can go to other users profiles to view people that they are followings and people that are following them. 
* DELETE: I can remove a user from my following list by unfollowing the user. 

