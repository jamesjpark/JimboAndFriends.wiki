# 1. Signup

When you first access the [website](https://jimbo-and-buddies.herokuapp.com/), you are greeted with a login page initially. Click the [signup button](https://jimbo-and-buddies.herokuapp.com/signUp) in order to signup. To signup, you will be required to enter a username, password, and userID. Choose and enter each, and click signup. If the username is already taken, you will be shown an error popup saying that a user already exists. Otherwise, you will be indicated a success popup saying your account has been created.

Your username will be public to other users, but no one will have access to your userID or password. Additionally, your userID and password are encrypted and stored in our application's database.

# 2. Login

When you first access the [website](https://jimbo-and-buddies.herokuapp.com/), you are greeted with a login page initially. Here you can enter your username, password, and userID. If any of these are incorrect, you will not be able to login and will also get a popup saying that you have entered your information incorrectly. We, unfortunately, cannot tell you which information you entered incorrectly to ensure the security of other users' accounts. 

If your information is entered correctly, you will be logged in and get a popup indicating a successful login.

# 3 Projects

After a successful login, you will be directed to the projects page. Here you will have the ability to not only view other projects and work with them but also create your own projects.

## 3.1 Adding a Project

Adding a project is simple, but there are few things you must be aware of. Please note the restrictions on project ID described in section 3.12.

### 3.11 Project Name

In order to add a project, you must assign a project name. Feel free to name your project anything you would like as long as it abides by community guidelines.

### 3.12 Project ID

You are also required to assign an ID to the project you are adding. This ID must be strictly numeric. If this ID already exists, you will be shown an error saying that the ID already exists, and you will need to choose a different ID.

### 3.13 Description

You are also able to add a description to your project to help other users learn more about it. Again, feel free to use anything you would like for the description as long as it abides by community guidelines.

### 3.14 Authorized Users

If you would like another user to be an authorized user for the project you are adding, please indicate those users here.

## 3.2 Working With Existing Projects

The application is structured to show existing projects similar to tweets in a twitter feed. Here you will be able you to see every project that exists and choose the ones you want to work with.

### 3.21 HWSet

If you would like to check in or check out hardware for a project, please type in the amount you would like to check in or check out in the HWSet you want to take from or add to. Then click check in or check out to update the quantity. Please note that you will not be able to check out more hardware than available or check in more hardware such that the total would exceed 100.

### 3.22 Join/Leave Project

If you would like to join a project and work with it, please click the join button for the project. If you are no longer planning on working on a project, please click the left button. Joining a Project makes the current user an authorized user of the project.

### 3.23 Edit Project Name and Description

On an existing project, click on the edit icon to edit the project's name and description. Edit the name and description as desired, and click update project to ensure that the project is updated successfully. You can only edit projectName and Description 

### 3.24 Delete Project

On an existing project, click the "x" icon to delete the project. You can only delete a project if you're an authorized user.