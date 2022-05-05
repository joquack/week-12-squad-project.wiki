## Splash Page

• As a (potential) user, I want to quickly learn/be reminded what the site is about and be excited about using it... so that I use it.

### Acceptance Criteria:
> •	There should be a content section that explains/shows/illustrates what the site is about <br>
> •	There should be a content section that vibes with the why/purpose and attitude of the site <br><br>


## Users

### Sign up / (?) Create 
•	As an unregistered and unauthorized user, I want to be able to register for authorized user access to the site... so that I can make further use of and contribute to the learning community and resources.

### Acceptance Criteria:
> •	There should be a nav link to the /users/signup page containing a sign-up form <br>
> •	The sign-up form should clearly indicate what information is necessary <br>
> •	If the sign-up form is submitted with invalid data, the form should re-render with error messages <br>
> •	If sign-up form is submitted correctly, I should be redirected to the questions posts page <br><br>

### Log in / (?) Post
•	As a registered and unauthorized user, I want to be able to login for authorized user access to the site... so that I can make further use of and contribute to the learning community and resources.

### Acceptance Criteria:
> •	There should be a nav link to the /users/login page containing a login form
> •	The login form should clearly indicate what information is necessary<br>
> •	If the login form is submitted with invalid data, the form should re-render with error messages<br>
> •	If the login form is submitted correctly, I should be redirected to the questions posts page<br><br>


## Question Posts

### Read
•	As a user, I can navigate to a page that displays all of the question posts... so that I can (a) see all recent activity on the site, and (b) conveniently peruse topics for those that may be interest.

### Acceptance Criteria:
> •	There should be a nav link to the /questions page<br>
> •	The list of question posts should be easy to read and distinguish from one another<br>
> •	Each question post (included on the list) should include a link to that question post's single resource page (/posts/:id)<br><br>

### Create
•	As a logged in user, I can create a new question post... so that I can participate in and gain assistance from the learning community, and contribute to the site.
 
### Acceptance Criteria:
> •	There should be a button in the nav bar to take me to a form for creating a new question post.<br>
> •	The question form should clearly indicate what information is necessary
> •	If the question form is submitted with invalid data, the form should re-render with error messages<br>
> •	If the question form is submitted correctly, I should be redirected to the particular question post page<br><br>

### Update
•	As a logged in user, I can edit my own question posts... so that I can make changes to my question posts as desired

### Acceptance Criteria:
> •	There must be new values in order to submit edit request<br>
> •	There must be a button that allows only the owner of a post to edit it<br>
> •	If there are submission errors, display those errors to user<br>
> •	A button should reveal an edit form with clear labels<br>
> •	A user should be able to cancel their edit<br><br>



## Answers Posts

### Read
•	As a user, I can navigate to a page that displays a particular question post with corresponding answers listed... so that I can see all the answers already given to that question

### Acceptance Criteria:
> •     There should be a nav link to the /questions page<br>
> •	The list of answer posts should be easy to read and distinguish from one another<br>
> •	The answers should be displayed in descending order of popularity (as indicated by ‘votes’)<br>
> •	Each answer post (included on the list) should include a upvote button that increases a vote for that answer by one<br><br>
	
### Create
•	As a logged in user, I can create a new answer post... so that I can participate in learning community, and contribute to the site. 

### Acceptance Criteria:
> •	There should be a form at the bottom of the question post page for creating a new answer post.<br>
> •	The answer form should clearly indicate what information is necessary<br>
> •	If the answer form is submitted with without input or with too much, the form should re-render with error messages<br>
> •	If the answer form is submitted correctly, I should remain on the question post page and see my newly posted question<br><br>

### Update
•	As a logged in user, I can edit my own answer posts... so that I can make changes to my answer posts as desired

### Acceptance Criteria:
> •	There must be input values in order to submit the edit request<br>
> •	There must be a button that allows only the owner of a post to edit it<br>
> •	If there are submission errors, display those errors to user<br>
> •	A button should reveal an edit form with clear labels<br>
> •	A user should be able to cancel their edit <br><br>

### Delete
•	As a logged in user, I can delete my own answer posts... so that I can remove my own content if I decide I'd like to

### Acceptance Criteria:
> •	Should only be able to delete the post if the logged in user owns the post <br>
> •	Moderators should be able to delete any post <br>
> •	Display a confirmation before deleting post with a cancel button <br><br>

