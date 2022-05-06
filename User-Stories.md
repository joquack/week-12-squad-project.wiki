## Replace default README File
**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 

### Acceptance Criteria
> •	Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 
<br>
<br>
<br>

## Replace default favicon File
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 

### Acceptance Criteria
> •	Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 
<br>
<br>
<br>

## Deploy for the first time
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.
 
### Acceptance Criteria
> •	The cloned starter app has been deployed to Heroku.
<br>
<br>
<br>

## Create About Links on the Home Page
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 

### Acceptance Criteria
> •	Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 
<br>
<br>
<br>

## Splash Page
**User Story**
> •	As a (potential) user, I want to quickly learn/be reminded what the site is about and be excited about using it... so that I use it.

### Acceptance Criteria
> •	There should be a content section that explains/shows/illustrates what the site is about <br>
> •	There should be a content section that vibes with the why/purpose and attitude of the site <br><br>
<br>
<br>
<br>

## Users

### Sign up / (?) Create 
**User Story**
•	As an unregistered and unauthorized user, I want to be able to register for authorized user access to the site... so that I can make further use of and contribute to the learning community and resources.

### Acceptance Criteria:
> •	There should be a nav link to the /users/signup page containing a sign-up form <br>
> •	The sign-up form should clearly indicate what information is necessary <br>
> •	If the sign-up form is submitted with invalid data, the form should re-render with error messages <br>
> •	If sign-up form is submitted correctly, I should be redirected to the questions posts page <br><br>

### Log in / (?) Post
**User Story**
•	As a registered and unauthorized user, I want to be able to login for authorized user access to the site... so that I can make further use of and contribute to the learning community and resources.

### Acceptance Criteria:
> •	There should be a nav link to the /users/login page containing a login form
> •	The login form should clearly indicate what information is necessary<br>
> •	If the login form is submitted with invalid data, the form should re-render with error messages<br>
> •	If the login form is submitted correctly, I should be redirected to the questions posts page<br><br>

***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 

### Acceptance Criteria
> •	(Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
> •	(Log In) A message is displayed to the end user indicating which fields are invalid. 
> •	(Sign Up) If the username/email already exists, the signup form fails
> •	(Sign Up) A message is displayed to the end user indicating which fields are invalid. 


***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

### Acceptance Criteria
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 
<br>
<br>
<br>

## Question Posts

### Read
**User Story**
•	As a user, I can navigate to a page that displays all of the question posts... so that I can (a) see all recent activity on the site, and (b) conveniently peruse topics for those that may be interest.

### Acceptance Criteria:
> •	There should be a nav link to the /questions page<br>
> •	The list of question posts should be easy to read and distinguish from one another<br>
> •	Each question post (included on the list) should include a link to that question post's single resource page (/posts/:id)<br><br>

### Create
**User Story**
•	As a logged in user, I can create a new question post... so that I can participate in and gain assistance from the learning community, and contribute to the site.
 
### Acceptance Criteria:
> •	There should be a button in the nav bar to take me to a form for creating a new question post.<br>
> •	The question form should clearly indicate what information is necessary
> •	If the question form is submitted with invalid data, the form should re-render with error messages<br>
> •	If the question form is submitted correctly, I should be redirected to the particular question post page<br><br>

### Update
**User Story**
•	As a logged in user, I can edit my own question posts... so that I can make changes to my question posts as desired

### Acceptance Criteria:
> •	There must be new values in order to submit edit request<br>
> •	There must be a button that allows only the owner of a post to edit it<br>
> •	If there are submission errors, display those errors to user<br>
> •	A button should reveal an edit form with clear labels<br>
> •	A user should be able to cancel their edit<br><br>
<br>
<br>
<br>


## Answers Posts

### Read
**User Story**
•	As a user, I can navigate to a page that displays a particular question post with corresponding answers listed... so that I can see all the answers already given to that question

### Acceptance Criteria:
> •     There should be a nav link to the /questions page<br>
> •	The list of answer posts should be easy to read and distinguish from one another<br>
> •	The answers should be displayed in descending order of popularity (as indicated by ‘votes’)<br>
> •	Each answer post (included on the list) should include a upvote button that increases a vote for that answer by one<br><br>
	
### Create
**User Story**
•	As a logged in user, I can create a new answer post... so that I can participate in learning community, and contribute to the site. 

### Acceptance Criteria:
> •	There should be a form at the bottom of the question post page for creating a new answer post.<br>
> •	The answer form should clearly indicate what information is necessary<br>
> •	If the answer form is submitted with without input or with too much, the form should re-render with error messages<br>
> •	If the answer form is submitted correctly, I should remain on the question post page and see my newly posted question<br><br>

### Update
**User Story**
•	As a logged in user, I can edit my own answer posts... so that I can make changes to my answer posts as desired

### Acceptance Criteria:
> •	There must be input values in order to submit the edit request<br>
> •	There must be a button that allows only the owner of a post to edit it<br>
> •	If there are submission errors, display those errors to user<br>
> •	A button should reveal an edit form with clear labels<br>
> •	A user should be able to cancel their edit <br><br>

### Delete
**User Story**
•	As a logged in user, I can delete my own answer posts... so that I can remove my own content if I decide I'd like to

### Acceptance Criteria:
> •	Should only be able to delete the post if the logged in user owns the post <br>
> •	Moderators should be able to delete any post <br>
> •	Display a confirmation before deleting post with a cancel button <br><br>
<br>
<br>
<br>

## Upvoting / Downvoting Answers
**User Story**
•	As a logged in user, I would like to upvote and downvote answer posts as way of engaging/participating in the learning community by sharing what I found helpful.

### Acceptance Criteria:
> •	Should have a distinctly displayed button for each (upvote and downvote) adjacent to each answer post.<br>
> •	A single user should be able to upvote or downvote a single answer post one time only.<br>
> •	Once a button is click that should be distinctly display to the user.
> •	A single user should be able to retract a upvote or downvote already given by clicking the same button again.<br>
> •	Should display answers in order of popularity (measured by upvotes) in a dynamic way so that as soon as an upvote is given that immediate change in popularity can be seen.<br><br>
<br>
<br>
<br>

## Tags  (Bonus)
**User Story**
•	As a logged in user, I would like to search and label questions by tag (type/category) so that I can more directly find and enable others to find relevant content.

### Acceptance Criteria:
> •	Should be to filter/ display questions according to tag<br>
> •	Should be able to set/attach multiple tags when creating a question post<br>
> •	Should be able to edit/delete tags when editing question posts (see question post user story)<br><br>
