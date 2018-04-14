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

