# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page, I can click a `Sign Up` button and a modal will appear. The signup modal will contain a form:
    * I would like to be able to enter my email or phone number, full name, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

#### Acceptance Criteria

- [ ] A link appears on the home page to "Sign Up" as a new user (only when not logged in).
- [ ] When an unregistered user clicks on the registration link/button, they are prompted to enter their desired username, full name, email address or phone number, and password, and to confirm their password.
- [ ] If the registration information is invalid, the unregistered user is alerted of the errors in their input(s).
- [ ] If the registration information is valid, a new user is created and the user is logged in.
- [ ] Once successfully registered and logged in, the user is redirected to the site's homepage that shows a feed of posts made by users they follow.
### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I am on the `/` page, a login form will be displayed that.
    * I would like to be able to enter my user credentials on a clearly laid out form.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

#### Acceptance Criteria

- [ ] User can enter their email, phone number, or username and password in a log-in form
- [ ] Upon successful completion of the log-in form the authenticated user splash page will render.
- [ ] When the user enters invalid data on the log-in form, the page will inform the user of the failed validations and repopulate the form with the valid entries (except password), so that the user can try again without needing to refill every input field.

### Log Out

* As a logged-in user, I can log out of my account so I can ensure that it is not used without my permission.
    * When I am on any page and I am logged in, I can click a button in the navigation bar to log out.
* When I click the logout button and navigate to a different page, I should remain logged out.
* When I am logged out, I can log in with a different account.
* When I am logged out, I should be able to log back in.

#### Acceptance Criteria

- [ ] When the user is logged in, a button appears in the navigation bar to log out.
- [ ] When the user clicks this button, the session ends and the user is logged out.
- [ ] When refreshing the page or traveling to other pages the user remains not logged in.
- [ ] The logged-out user can log back in or log in with a separate account without issue.

### Demo User Enablement

* As an unregistered and unauthorized user who wants to demo Bathing Ape, I can enter the site via a single-button click on the splash page
    * so that I can view features of the website without creating an account.

#### Acceptance Criteria
- [ ] On the splash page, any user can view a “Demo User” button.
    - [ ] Upon clicking the button, the user can access all features of the site with session-based authentication.

## Posts

### Create Posts
* As a logged-in user, when I am on any page, I will be able to create a post to share with my followers by choosing a NavLink in the navigation bar.
* When I click the `+` button in the navigation bar, I see a form for creating a new post.
* When I enter invalid data on the `Create Post` form, the page will inform me of the failed validations.
    * so that I can try again without needing to refill every input field.
* I can see a button to submit the post.

#### Acceptance Criteria.
- [ ] A logged-in user who is on any page sees a `+` button in the navigation bar.
- [ ] After clicking the `+` button, a form for creating a post is rendered.
- [ ] The form has inputs where the user can upload an image, set a caption, and add a location to the post.
- [ ] When the user enters invalid data on the `Create a post` form, the page will inform the user of the failed validations.
- [ ] When a user submits the post, the user remains on the page that they were on.

### Read Posts
* As an authenticated user, I can view all recent posts made by people I follow by scrolling through the feed on "/".
* If I want to view all posts from a specific user, I can click on a username to be redirected to `/:username/` to see that user's posts.
*If I want to see more information on a specific post, I can click on the post and a modal will pop up that allows me to see the post, its comments, and a form to create a new comment or like the post via "/posts/post:id"

#### Acceptance Criteria
- [ ] The user can click on a username to view another user's profile page.
- [ ] Only logged in users can view `/:username`.
- [ ] Only logged in users can view `/posts/:postId`.

### Update Posts
* As a logged-in user visiting `/posts/:postId`, I can edit the post that I have created
    * so that I can change the caption or location of the post.
* I should not be able to edit any posts that I have not created.

#### Acceptance Criteria
- [ ] When the user is viewing a post that they have created, the user can click a button to edit the post.
- [ ] When pressing the button, the user will be taken to a pre-filled form with the post’s information. The user can then change the caption and/or location of the posts.
- [ ] When the user presses the submit button, the post will update and the changes will be shown on the website.
- [ ] When viewing a post that the user did not create, the user will not be able to edit the post.

### Deleting Post
* As a logged in user visiting `/post/:postId`, I can delete the post that I have created
    * so that when I no longer want to share a post with others, I can remove it.
* I should not be able to delete any posts that I have not created.
* When I delete a post, I also delete all the comments and likes associated with the post.
* I should be able to make a post with the same image/description/location as the one that I deleted.

#### Acceptance Criteria
- [ ] When the user is viewing a post that they have created, the user can click a button to delete their post.
- [ ] When the user clicks the button, the post and all comments and likes associated with the post will be deleted.

## Likes

### Creating a Like
* As a logged-in user, I can like posts.
* When I am viewing a post, I can click a button to create a like on that post. My like will be added to the running total of likes associated with that specific post.
 

#### Acceptance Criteria
- [ ] When a logged-in user is viewing a post, they can click a 'heart' button to add a new like to the post.

### Reading a Like
* As a logged-in user who is viewing a post, I can view it's total "likes".

#### Acceptance Criteria
- [ ] When a logged-in user is viewing a post, the post's "likes" are displayed.


### Editing/Deleting a Like
* As a logged-in user and viewing a post that I have liked, I can delete the like that I have created.
* I will only see a `Unheart` button if I am a user who liked the post.
* When I click the `Unheart` button, the like will no longer exist.
* I will not be able to delete the likes that other users have created.
* I will be able to re-like the same post at any time.
* After I have successfully deleted a like, the current page will re-render.

#### Acceptance Criteria
- [ ] When a user is viewing a post, a `unheart` button will be visible.
- [ ] The user will only see a `unheart` button only if they currently "like" the post 
- [ ] When the user clicks the `unheart` button, the like will be deleted.
- [ ] A user cannot delete a "like" that they have not created.
- [ ] A user will be able to create a new like on the same post that they have deleted.
- [ ] Upon successful deletion of a card, the current page will re-render.
