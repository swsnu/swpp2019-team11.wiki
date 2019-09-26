## `Log In`
* Actors: All site user
* Precondition: The user has to be registered
* Trigger: User clicks on the "Log In" button at the main page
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
* Trigger: User clicks on the "Sign up" button at the main page
* Scenario:
  1. The page displays a form with three fields "E-mail", "Password" and "Password Confirmation". Below the form, there is "Sign up" button.
  2. The User fills out the three fields with his/her E-mail and preferred password.
* Exceptions & Required Behaviors:
  1. The user does not fill out all fields to Sign up.
     * Pop up an alert "Please fill in the missing fields."
  2. The user fills out the password Confirmation and password differently. 
     * Pop up an alert "Incorrect Password confirmation." and empty the filled text
* Acceptance Test:
Given the user has filled out appropriate Sign up information.
When the user clicks on the "Sign in" Button
Then the user should see "Successfully Registered!"