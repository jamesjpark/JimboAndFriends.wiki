# Web UI/Backend Scalability
* Creating components in React has by far helped the most with scalability in our Web UI
* Components created: HWSet, Join, Login, Popups, Projects, ProjectsForm, ProjectsList, SignUp
* For many of the components it is easy to add a new function or element such as a button or input in react
* Creating the functionality of those elements however requires the creation of a new API or reuse of existing API
* For example to create a button to edit the description you would need to add a new button and API to edit the description through the backend
* For scalability of API we could make calls to data more efficient
* Scaling up in terms of more pages and components and reusing components for different pages. For example, a header is used on every page


# Database Scalability
* We chose to use MongoDB for our DB and organized our DB into 2 collections: projects and users
* In the project collection we have a different document for each different project and its relevant information
* In each user collection we have a different document containing the user’s username and encrypted password and userID
* By having our information organized as such, we are able to add as many projects and users to the database and pull information from these documents reusing the code to add/get information
* As our collections gets larger, it will get slower to search through it, but we can do a few things to increase scalability and speed:
    * Compress information within our documents
    * Add a custom method to search through documents faster
    * Ex: Add an extra attribute that contains the numeric value of the first letter of a username/project (a=1, b=2, c=3, etc.), so we only have to search through projects/usernames that contain the first correct letter
![Screen Shot 2022-11-30 at 5 33 22 PM](https://user-images.githubusercontent.com/61858661/204930631-f6c1c913-dc9e-4719-973f-b743242fc349.png)
![Screen Shot 2022-11-30 at 5 33 57 PM](https://user-images.githubusercontent.com/61858661/204930709-02fed718-4b8f-4944-89b9-c2edd051da5d.png)


