# User Stories

## Users
### Sign Up

* As an unregistered and unauthorized user, sign up for the website via a sign-up button on the navigation bar. I will redirect you to the Sign Up Module.
  * When I'm on the `/` page (inside of Sign Up Module):
    * I would like to be able to enter a new username, my first/last name, email, brief bio, profile photo as image URL, and password.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Login
### Create
* As a registered and unauthorized user, I want to be able to log in to the website via a login button on the navigation bar. I will redirect you to the Login Module.
  * When I'm on the `/` page (inside of Login Module):
    * I would like to be able to enter my username and password
    * I would like the website to log me in upon successful completion of the login form to `/discover`.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Read
* When logged in, I can go to my own profile at `/users/:userId`
  * Here I will see all my posts

### Update | Delete
* In the hamburger profile in the nav bar, I can update and delete info of the logged-in user.

### Demo User

* As an unregistered and unauthorized user, There will be a 'DEMO USER' button on both the signup and login modules to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the signup or login modules:
    * I can click on a Demo User button to log in and allow me access as a normal user.

### Logout

* As a logged-in user, I want to log out via a logout button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.

## POSTS

### Create | Post

* As a logged-in user, I want the availability to post.
  * When I'm on the `/post/create` page:
    * I can create a post given the following inputs
      * Photo | Title | Location | Description | Tips
    * Once completed, you will be redirected to the post `post/:postId`
    * Can also be found at `users/:userId/:postId'

### Read | Get

* As a logged in _or_ logged out user, I want to be able to view a discover page with all posts in a grid to click through.
  * When I'm on the `/discover` page:
    * I can view posted photos.
      * Once I click on a photo, it will take me to that specific post
      * `/post/:postId`

### Update | Put

* As a logged-in user, I want to be able to edit my own POST by clicking an Edit button associated with the POST's page `/post/:postId`
  * When clicked, EDIT POST MODULE will show with prefilled information that you can update.

### Delete
* As a logged in user, I want to be able to delete my own POST by clicking the delete button the post appears (or only in `/post/:postId`)
  * When clicked, DELETE POST MODULE will DELETE POST.

## COMMENTS

### Create | Post

* As a logged-in user, I can post a comment on a user's post (`/post/:postId`)
  * When I'm on the `/post/:postId` page:
    * I can create a comment by pushing 'POST COMMENT' button
    * It will post the comment on that `/post/:postId` page