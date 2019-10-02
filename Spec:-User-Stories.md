## `Log In`
* Actors: All site user
* Precondition: The user has to be registered
* Trigger: User is at the login/signup page
* Scenario:
  1. The page displays a form with two fields "ID" and "Password". Below the form, there is "Log In" button.
  2. The User fills out the two fields with his/her login information.
* Exceptions & Required Behaviors:
  1. The user does not fill out all fields to log in
     * Pop up an alert "Please fill in the missing fields."
  2. The user fills inappropriate ID or Password
     * Pop up an alert "Incorrect ID or Password." and empty the filled text
* Acceptance Test: \
Given the user has filled out appropriate login information. \
When the user clicks on the "Log in" Button \
Then the user should see "Successfully Logged In!"

## `Sign up`
* Actors: All site user
* Precondition: The user has to be not registered yet.
* Trigger: User is at the login/signup page
* Scenario:
  1. The page displays a form with four fields "E-mail", "ID", "Password" and "Password Confirmation". Below the form, there is "Sign up" button.
  2. The User fills out the four fields with his/her E-mail, ID and preferred password.
* Exceptions & Required Behaviors:
  1. The user does not fill out all fields to Sign up.
     * Pop up an alert "Please fill in the missing fields."
  2. There is a duplicated E-mail or ID in previously registered accounts.
     * Pop up an alert "There is duplicated E-mail or ID." and empty the filled text
  3. The user fills out the password Confirmation and password differently. 
     * Pop up an alert "Incorrect Password confirmation." and empty the filled text
* Acceptance Test: \
Given the user has filled out appropriate Sign up information. \
When the user clicks on the "Sign in" Button \
Then the user should see "Successfully Registered!"

## `Log out`
* Actors: Site users logged in
* Precondition: The user has to be logged in
* Trigger: User clicks the log out button on the my ID
* Scenario:
  1. Pop up the message “Do you really want to log out?”.
  2. The user clicks yes, then be logged out.
* Exceptions & Required Behaviors:
  If the user is doing some work when clicking the button, that work will be quitted.
* Acceptance Test:
  When the user clicks on the “log out” button
  then the user should see pop up message.
  Click yes, then the user will be logged out.


## `Go to Cart`
* Actors: All site user
* Precondition: The user has to be registered
* Trigger: User clicks the Profile button at the right top
* Scenario:
  1. Below the button, "My Cart" and "Log Out" buttons appears.
  2. The User Clicks "My Cart" button. 
* Exceptions & Required Behaviors:
  * no expected exceptions
* Acceptance Test: \
  When the user clicks on the "My Cart" button \
  Then the user should see "Cart" page

## `Return to Home`
* Actors: Site user that navigated other pages in the site
* Precondition: The user has to be registered
* Trigger: User is at the other page(ex: search for survey, cart, survey information tab, Home... )
* Scenario:
  1. On one side of pages, there is button for going home. 
  2. The User clicks the button.
* Exceptions & Required Behaviors:
 The operations that were going on stop and the page moves to Home.
* Acceptance Test: 
 Given the user is at page excluding login page.\
 When the user clicks on the Button to home, then the user should see page ‘Home’.

## `Filter Searched Results`
* Actors: All site user
* Precondition: The user has searched for survey
* Trigger: User is at Search result page
* Scenario:
  1. At the left column of the page, there are two text forms for each filtering criteria (Response number, etc...)
  2. User fills out the range value for each criteria (leave empty for unlimited)
  3. User clicks the "Apply" button at the bottom
* Exceptions & Required Behaviors:
  1. The start value is bigger than end value in certain criteria
    * Shows up a red message "Please check the range of the value" under corresponding criteria
* Acceptance Test: \
Given that the user filled out some of (can be none/all of) the range value for filtering criteria \
When the user clicks on the "Apply" Button \
Then the user should see all the search results matching with the criteria \
And should not see any search results not matching with the criteria

## `Perform Relationship Analysis among Surveys in Cart`
* Actors: All site user
* Precondition: The user has at least two surveys in his/her cart
* Trigger: User is at Cart page
* Scenario:
  1. At the left side of each surveys in Cart, there is a check box corresponding to each survey
  2. User checks from two to ten surveys in his/her Cart
  3. User clicks on "Analysis" button
* Exceptions & Required Behaviors:
  1. There is no relevant results to show
    * Show message "No Relevant Items Found" where relevant result used to appear
  2. User selected too many surveys
    * Shows up an alert message "Please select at most 10 items"
* Acceptance Test: \
Given that the user selected 2~10 surveys in his cart \
When the user clicks on the "Analysis" button \
Then the user should see relevant survey item pairs at the left side of the page \
And the results should be sorted in decreasing order of similarity