Below are all of the API calls for our Django Server. Each API call is stored in its respective urls.py file within the source code.

Registration - This is the REST API call to register a new user.
rest-auth/registration/
Body Parameters:
username username_value
password1 password_value
password2 password_value
Where password1 and password2 match.

Login - This is the REST API call you to login to the the server.
rest-auth/login/
Body Parameters:
username username_value
password password_value
Where username is a valid username in the database, and password is the user's corresponding password.

Logout - This is the REST API call to logout of a currently logged in session.
rest-auth/logout/
Body Parameters:
None
Headers:
Authorization JWT (token string)
Where JWT_Token is the same token that was assigned to the user when they logged in.

Change Password - This is the REST API call to change the user's password.
rest-auth/password/change/
Body Parameters:
new_password1 new_password_value
new_password2 new_password_value
Headers:
Authorization JWT (token string)

List Users - This is the REST API call to list all users and their pks.
GET server/users/
Body Parameters:
None
Headers:
Authorization JWT (token string)

Search User By Name - This is the REST API call to search for a user based on their user name.
GET server/get_search_user/?search_user_name=(username)/
Where username is the name of a user in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Search User By Email - This is the REST API call to search for a user based on their email.
GET server/get_search_user/?search_email=(user_email)/
Where user_email is the email of a user in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Deactivate (Delete) User - This is the REST API call to deactivate a user's account.
GET server/deactivate_user/?username=(user)/
Where user is a valid username in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Activate (Enable) User - This is the REST API call to activate a user's account which had been disabled.
GET server/activate_user/?username=(user)/
Where user is a valid username in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)

List Project - This is the REST API call to list the user's projects.
GET platform/project/
Body Parameters:
None
Headers:
Authorization JWT (token string)

List Portfolio - This is the REST API call to list the user's portfolio.
GET platform/portfolio/
Body Parameters:
None
Headers:
Authorization JWT (token string)

Create Portfolio - This is the REST API call to create a new portfolio.
POST platform/portfolio_write/
Body Parameters:
user primary_key_of_user
image image_file
Headers:
Authorization JWT (token string)

Create Project - This is the REST API call to create new project.
POST platform/project_write/
Body Parameters:
name name_of_project
description description_of_project
Headers:
Authorization JWT (token string)

Delete Project - This is the REST API call to delete a project.
GET platform/delete_poroject/(projectname)/
Where projectname should be the name of a project in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Delete Portfolio - This is the REST API call to delete a user's portfolio.
GET platform/delete_portfolio/(username)/
Where username should be the name of a user in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Follow - This is the REST API call to follow a user.
POST platform/followers/
Body Parameters:
user_from primary_key_of_user
user_to primary_key_of_user
Headers:
Authorization JWT (token string)

List Followers - This is the REST API call to list all followers.
GET platform/followers/
Body Parameters:
None
Headers:
Authorization JWT (token string)

Unfollow - This is the REST API call to unfollow a particular user.
GET platform/unfollow/(pk_to)/(pk_from)
Where pk_to is the user being followed, and pk_from is the user who is the follower.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Search Project By Name - This is the REST API call to search for a project based on the project name.
GET platform/project/get_search_project/?search_proj_name=(proj_name)
Where proj_name is the name of a project.
Body Parameters:
None
Headers:
Authorization JWT (token string)

Search Project By User - This is the REST API call to search for a project based on the user.
GET platform/project/get_search_project/?search_user_projs=(user_pk)
Where user_pk is a user's primary key in the database.
Body Parameters:
None
Headers:
Authorization JWT (token string)