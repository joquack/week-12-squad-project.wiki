API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Signup
* A user must be able to sign up 
> POST /signup

# Login
* A user must be able to Login
> POST /login
* A user must be able to go to the login page
> GET /login

# Profile
* A user must be able to load their profile page
> GET /user/:id

# Profile Update
* A user must be able to sign up 
> Update /user/:id/update

# Home
* A user must be able to go to the home page with list of questions
> GET /

# Question
* A user must be able to click on a list of question go to the question
> GET /question/:id

# Post A Question
* A user must be able to get and post a question in a form
> GET /question/new-question
> POST /question/new-question

# Post Answers and Upvote/Downvote
* A user must be able to post answers to a question
> POST /question/:id

