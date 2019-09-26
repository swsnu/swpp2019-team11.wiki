## `(Example) Create Tour`
* Actors: Traveler or Guide User
* Precondition: The traveler or the guide has to be a registered user and logged in
* Trigger: User clicks on the “Create Tour” button
* Scenario:
  1. The page displays a map with all the map markers that the route that the user has created
  2. On the left you can find buttons to access all the information of the tour such as: Name of
     the tour, begin and end times of the tour, description of the tour, description of the
     places of route, dates in which the tour is available, transportation means.
* Exceptions & Required Behavior:
  1. The user does not fill out all fields to create the Tour.
     * Pops up the alert message with the list of missing fields.
* Acceptance Test:
Given the user has fill out all the required fields to create the tour
When the user clicks on the “Create Tour” Button
Then the user should see “Your tour has been created”
***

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