# User-facing routes

***
## /login
### Log in page
This page displays a log in form
* **GET /login**
* **POST /login**
***

## /signup
### Sign up page
This page displays a signup form.
* **GET /signup**
* **POST /signup**

***

## /
### Homepage
This page displays the logo, as well as a navigation bar with login/signup or logout buttons. 

* **GET /**

***

## /questions
### Questions Page
This page displays all posted questions. There is a button to add a new question. Logged-in users have the option to delete and edit posts they have created.
* **GET /questions**

***

## /questions/:id
### Individual Questions Page
This page displays individual questions with their associated answers. The owner of the question has the option to edit or delete the question.
* **GET /questions/:id**
* **PUT /questions/:id**
* **DELETE /questions/:id**

***

## /questions/new-question
### New Question Form
This page displays a form for a logged-in user to post a question.
* **GET /questions/new-question**
* **PUT /questions/new-question**

***

## /questions/:id/new-answer
### New Answer Form
This page displays a form for a logged-in user to post an answer to a specific question.
* **GET /questions/:id/new-answer**
* **PUT /questions/:id/new-answer**