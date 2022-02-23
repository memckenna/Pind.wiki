A list of user stories and acceptance criteria for each user story.

## Account Login and Sign Up
* Signup: As an unregistered/unauthorized user, I want to be able to sign up for the site homepage.
   * On the /signup page:
      * I would like to enter my email, password, and age to sign up.
      * I would like to automatically get logged in after sign up and be redirected to the Pind 
        Feed Page
        * So I can seamlessly access the site’s functionality.
   * If I enter invalid sign up info:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the 
        form with my valid entries.
        * So I can try again without needing to refill form data.

* Account Log In: As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the /login page:
      * I would like to be able to enter my email and password to log in.
      * I would like to be logged in automatically upon successful completion of the login form and be 
        redirected to the Feed Page.
        * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the login form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the 
        form with my valid entries.
        * So that I can try again without needing to refill forms I entered valid data into.

* Account Log Out: As a logged in user, I want to log out via an easy to find log out button on the profile dropdown on the navigation bar.
   * While on any page of the site:
     * I would like to be able to log out of my account and be redirected to a splash page.
       * So that I can easily log out to keep my information secure.

* Authenticated Users: If I am already authenticated and logged in, if I navigate to the root of the site, I will automatically get redirected to /dashboard(maybe feed)/.
   * If I am not authenticated already, I will be redirected to the splash page where I have the option to log in or sign up.


## User Profile
* CREATE: After successfully signing up, my profile page will be created.
* READ: On the profile page, I will be able to view the profile details (profile picture, name, username, followers/following(BONUS)) and the option to create boards or see the boards that I have created. I will also be able to access other users profiles.
* UPDATE(Bonus): On the profile page, I will be able to edit my profile by clicking the Edit Profile button where I can update account details (photo?, first and last name, about, and username).


## Boards
* CREATE: As a logged in user, I want to be able to create a board by clicking on the plus button on my user profile page or while creating a pin(will implement when I add this feature later).
  * On the create/add modal:
     * I can add a name/title for my board.
  * After creating the board, I want to see the board appear on my user profile to confirm that it has been created.
     * Upon creation, no pins will have been added and a default picture will appear.

* READ: As a logged in user, I will be able to view all the boards that I have created. Also, I will be able to access other user's profiles to view boards that other users have created.
  * While on a profile page:
     * I will be able to see all the boards that have been created.
     * I can click on a board to see all the pins that have been saved to that board

* UPDATE: As a logged in user I will be able to edit a board that I created:
  * When I am on my own user profile:
     * I can hover over the board and click on the edit button for the board to edit the name/title.
  * When on a single board page:
     * I can edit the board by selecting the edit button from the dropdown at the top of the page.
* DELETE: As a logged in user, I will be able to delete a board that I created.
  * When I am on the edit board modal: 
     * I can delete the board by selected the delete button at the bottom of the modal.


## Pins
* CREATE: As a logged in user, I can click the plus button on the bottom right corner to create a new pin by inserting a photo url, adding a title, and an optional description and source link. BONUS feature - user will be able to connect it to a board.
  * On the create/add pin page/modal:
    * I can upload a photo URL and be able to add a title, description, and a link to the pin.
  * After creating the pin, I want to see that pin appear at the bottom of the feed page to see that it has been created.

* READ: As a logged in user, I want to be able to view other peoples pins that I follow as well as pins that are recommended and be able to continuously scroll down until my feed ends.
  * On profile page:
    * I can view all the pins that I have created/saved inside my boards or that other users have created/saved inside their boards.
  * On feedpage:
    * I can view all the pins that other users have created and pins that I have created.
  * While on a single pin:
    * I will be able to see the pin details page displaying the picture, title, and the optional description and source_url.

* UPDATE: As a logged in user, I want to be able to edit a pin that I have created.
  * On the feed page:
    * I will be able to update the pin by clicking on the pin detail page and selecting the edit button to edit the title, description and 
      source link.

* DELETE: As a logged in user, I want to be able to delete a pin that I have created.
  * On the edit pin modal:
    * I can select the delete button to delete the pin and be redirected back to the feed page.


## Feed/Dashboard
* READ: On the feed/dashboard page, I can view all the pins that other users have created along with pins of users that I follow and be able to continuously scroll down until my feed ends.

## Pins_Boards (BONUS)
* READ: As a logged in user, I want to be able to view all the pins that I have added to my boards.
   * On the user profile:
      * I will be able to click on the board to view all the pins that have been saved to the board.
* CREATE: As a logged in user, I want to be able to add a pin to a board that I have created.
   * On the user pin feed page:
      * I will be able to save a pin to a board that I have created by hovering over the pin and clicking on the board options modals to pick 
        a board to save the pin to.
   * On the create pin modal:
      * I will be able to select a board to save my pin to when creating a new pin.
* UPDATE: As a logged in user, I want to be able to edit a pin on a board that I have created. 
   * On the users single board page:
      * I will be able to hover of a pin to select the edit pin modal and have the option to update what board the pin will belong to.
* DELETE: As a logged in user, I want to be able to delete a pin from a board that I have created. 
   * On the users single board page:
      * I will be able to hover of a pin to select the edit pin modal and have the option to delete a pin from board.

## Follows (BONUS)
* CREATE: On the pin detail modal and on other users profile page, I can follow or unfollow a user's profile.
* READ: On my profile page, I can view all the people that I am following as well as all the people that are following me. Additionally, I can go to other users profiles to view people that they are followings and people that are following them. 
* DELETE: I can remove a user from my following list by unfollowing the user. 

