# Frontend Routes

## **User-facing routes**

## /login

**Log in page**
This page displays a log in form

   * GET /login

   * POST /login

## **/signup**

**Sign up Page**
This page displays a signup form.

  * GET /signup

  * POST /signup

## **/**

**For Logged In Users:** 

This page displays ten Stories, as well as a navigation bar with a search input, login/signup or logout buttons as well as a saved lists button, a notifications button and the website logo. Logged in users can save the Stories on this page to their lists. (Might add dropdown menu for stories to give additional options later.) The page will display "Following" and "Recommended for You" tabs as well as a footer that lives on the right side of the page.

**For Logged Out Users:** 

The page is much the same except that there is no "Following" tab or saving, or notifications functionality. Links for "Our story," "Membership," "Write," and "Sign In" populate the nav bar to the left of a "Get started" button. The header prompts logged out users to "Start Writing" with a button. Below the header is the "Trending on Eerium" story section. Featured stories are posted below the trending section. The footer remains to the right of the page and only sticks to the bottom of the trending section.

  * GET /

## **/new-story**

This page displays a form with which a logged in user can craft a new Story, as well as a navigation bar with the website icon, a statement saying "Draft in (Username)" as well as a "Publish" button, an ellipses menu with options to edit the draft or share it, a notifications button and a User menu button. Below the navigation bar will be two text fields to input a "Title" and "Story" with "Tell your story..." written as a placeholder in the Story text field. To the left of either text field, when selected, there will be a plus sign icon that opens a menu for options such as inserting images, videos, and other functionalities.

  * POST /new-story

## **/username/title/:id**

This page displays another user's story that they have written. On this page the logged in user (or logged out user) can read the story and a link to the author's profile page as well as other links that they might have provided. These links will be found under the Title and above the Story itself. Beneath the story the user can find options to subscribe (follow) the author, as well as buttons to Like the story, Comment on the story and will see a repeat of all the links posted above. Below these links are more links to recommended content followed by the footer that contains text sections titled: "Learn more," "Make Eerium yours," and "Write a story on Eerium."

  * GET /username/title/:id

## **/username.(/?)eerium**

This page displays the profile for a specific user. On this page, logged in users will see a navigation bar that holds buttons for a drop down menu, search bar, "Upgrade" button and "Home" button in the shape of the website icon. The header for the page is a user-selected image that bears their Username. Below the header is another navigation bar that holds buttons for "Follow," "Direct Subscription," "Lists" and "About" as well as a button that displays how many followers they have that directs the user to a page that contains a list of all the author's followers. 

## **/username/followers**

This page displays the followers of a specific user. On this page, both logged in users and logged out users will see the followers of this user. Users on this page will see a "Follow "button to follow this user, a message button to send message to this user. This user's profile is also accessible on this page. The list of followers allow users to follow by clicking the "Follow" button. Each follower's introduction, name, and profile image can be seen on this page.

  * GET /username/followers

## **/username/following**
This page displays a specific user's followers. On this page, both logged in users and logged out users will be able to see users and publications that this user follows. Logged in users on this page will see a "Follow "button to subscribe to the creator, and a message button to send a message to the creator. The creator's profile is also accessible on this page. The list of followers, "People" and "Publications" provides a button that allows users to follow by clicking a "Follow" button. Each creator's introduction, name, and profile image can be seen on this page.

  * GET /username/following
