# User Authentication

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
### When I'm on the /sign-up page:
* I can enter my email, username, and password into a clear form.
* Upon successful submission, I am logged in and redirected to the homepage.
### When I submit invalid data:
* I am informed of validation errors and my valid inputs (except password) are repopulated so * I can correct the errors without re-entering all data.

## Log In

* As a registered and unauthorized user, I want to log in via a log-in form.
### When I'm on the /login page:
* I can enter my email and password.
* Upon successful login, I am redirected to the homepage.
### When I submit invalid data:
* I am informed of validation errors and valid inputs are repopulated (except password).
### Demo User

* As an unregistered and unauthorized user, I want a demo user button on /sign-up and /login pages.
### When clicked:
* I am logged in as a demo user and redirected to the homepage.
### Log Out

* As a logged-in user, I want a clear "Log Out" button on the navigation bar.
When clicked:
* I am logged out and redirected to the homepage.
## Cruz Management (Full CRUD using Google Maps)
### View All Cruz(s)

* As a user, I want to view all cruz(s) on a map.
### Each cruz should display:
* Name, location, average rating, and image.
* Clicking a cruz directs me to its detail page.
### Create a Cruz

* As a registered user, I want to create a cruz via a form.
### Form includes fields like:
* Name, description, location (integrated with Google Maps), and images.
* After submission, I am redirected to the cruz detail page.
### Update a Cruz

* As a registered user, I want to update my cruz details.
### On the cruz detail page:
* I can edit fields like name, description, location, and images.
* Upon saving, the updated information is displayed without refreshing the page.
### Delete a Cruz

* As a registered user, I want to delete my cruz.
### On the cruz detail page:
* A delete button asks for confirmation.
* After confirmation, the cruz is removed, and I am redirected to the homepage.
## Reviews (Full CRUD)
### View Reviews

* As a user, I want to view reviews for a cruz on its detail page.
### Each review displays:
* Username, date, rating (stars), and review text.
* A heading shows the average rating and total review count.
### Create a Review

* As a registered user, I want to add a review for cruz(s) I don’t own.
### On the cruz detail page:
* A "Write Review" button opens a modal form.
* The form includes:
* Text input, star rating (1–5), and submit button.
* After submission, the new review is displayed, and the average rating is updated.
### Update a Review

* As a registered user, I want to edit my reviews.
### On the cruz detail page:
* An "Update Review" button opens a pre-filled modal form.
* I can modify the text and rating.
* Upon submission, the updated review is displayed.
### Delete a Review

* As a registered user, I want to delete my reviews.
### On the cruz detail page:
* A "Delete Review" button prompts confirmation.
* After confirming, the review is removed, and the average rating updates.
## Profile Management (Partial CRUD)
### Edit Profile

* As a logged-in user, I want to update my profile picture and information.
### On the profile page:
* I can upload a new profile picture and edit my bio.
* Changes save and display immediately.
### Manage Photos

* As a logged-in user, I want to add/delete photos to my profile.
* I can upload multiple photos or remove existing ones.
## Followers (Partial CRUD)
### Follow Users

* As a registered user, I want to follow other users.
### On their profile page:
* A "Follow" button adds them to my following list.
### Unfollow Users

* As a registered user, I want to unfollow users.
### On their profile page:
* An "Unfollow" button removes them from my following list.
## Favorites (Partial CRUD)
## View Favorites

* As a registered user, I want to view my favorite cruz(s).
* A "Favorites" page displays cruz tiles with names, ratings, and images.
### Add to Favorites

* As a registered user, I can favorite cruz(s) from their detail page.
* As a registered user, I can favorite cruz(s) from the view all cruz(s) home page.
### Remove from Favorites

* As a registered user, I can unfavorite cruz(s) from the favorites page, detail page, or the view all cruz(s) page.