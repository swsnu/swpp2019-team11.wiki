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
* Acceptance Test:
Given the user has filled out appropriate login information.
When the user clicks on the "Log in" Button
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
* Acceptance Test:
Given the user has filled out appropriate Sign up information.
When the user clicks on the "Sign in" Button
Then the user should see "Successfully Registered!"