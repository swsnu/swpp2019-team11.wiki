## `(Example) Create Tour`
* Actors: Traveler or Guide User
* Precondition: The traveler or the guide has to be a registered user and logged in
* Trigger: User clicks on the “Create Tour” button
* Scenario:
  1. The page displays a map with all the map markers that the route that the user has created
  2. On the left you can find buttons to access all the information of the tour such as: Name of
     the tour, begin and end times of the tour, description of the tour, description of the
     places of route, dates in which the tour is available, transportation means.
* Exceptions: The user does not fill out all fields to create the Tour
* Acceptance Test:
Given the user has fill out all the required fields to create the tour
When the user clicks on the “Create Tour” Button
Then the user should see “Your tour has been created”
***
