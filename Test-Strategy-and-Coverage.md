# Frontend Testing
* For unit testing with JEST in javascript of the web application there are a lot of different components to test
* We have a login, signup, and project pages
* For the login page we have 3 inputs and 2 buttons; For unit testing of these elements we can mock test the function called when clicking login and signup buttons
* For the inputs we can test if any inputs are taken when a user types
* In unit testing of the pages we can check if a project exists on the page if it already exists in the database
* We also have other components such as HWSet, Header, Projects, ProjectsForm, Authorized, etc.
* In React there are a lot of onclick functions to test including login, signup, new project, deletion of projects
* For coverage of most of the code it is needed to test these functions individually.
* A lot of these functions however use axios/api calls so we can test this in pytest

# Backend Testing
* API Testing with Pytest
* Unit testing for these components is similar to testing login, signup, and project pages as they are elements used within those pages
* For API testing in Pytest we would have to call the API and check if it returns the correct data
* We can check if the API call returns an error. For example calling the signup API for a new user and checking to see if the password and userid are encrypted correctly
* Calling deletion and checking to see if deleting a project causes it to not appear in the database
* Checking the hardware sets by calling check in or check out and seeing if the value has changed within the database
* Checking the create project API by calling it and seeing if it exists in the database
