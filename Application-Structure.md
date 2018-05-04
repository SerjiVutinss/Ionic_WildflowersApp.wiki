In this section, I will give an overall view of the application's components and the design decisions I made while working on the project.

# Overall Structure

The application consists of a number of components and multiple pages which can be navigated to and from.

## The HomePage Component 

This is treated as the starting point of the application and contains a menu which allows users to log in/log out of the application and open the user setting page.

There is also a button which will lazy load the WildflowersPage.

## The LoginPage Component

This component is navigated to when a user attempts to log in.
   * This component uses the AfAuthProvider provider to utilise Firebase authentication through the AngularFire2 library.
   * User signup functionality is disabled, so application users must be added through the Firebase console.
   * The LogIn button can only be clicked once a valid email address has been entered in the email field.
   * If an invalid email and password combination is entered, an error is displayed above the LogIn button.
   * Once logged in, the application navigates back to the HomePage.

## The UserPage Component 

This page can be navigated to from the main menu.  It allows users to set a Display Name and choose a default layout option when viewing the WildflowerPage.
   * This page has an authentication guard, meaning that the page can only be accessed when a user has logged in to the application.
   * If changes are made to any of the options on this page and the Update button is clicked, these options will be stored using the Ionic Storage module.  **Note:** The only setting that has actually been implemented elsewhere in the application is the Default View Type option (see next point).
   * The Default View Type determines how the WildflowersPage will be displayed when navigated to. (see WildflowersPage -> Layout)

## The WildflowersPage Component 

This is the main part of the application.  It displays data retrieved from Firebase in two tidy layouts which I will call Card View and List View.

Clicking on any item in either Card View or List View will open the WildflowerDetailPage for that item.

At the top of this page are three buttons, which are, from left to right - Sort, Filter and Switch View.
   * Sort - opens an ActionSheet which allows the user to sort the entire list of items in four different ways.
   * Filter - opens a Popover with a text field and button which allows the user to filter the list of items based on a string value.  This functionality only filters the list by the Common Name attribute.
   * Switch View - switches the page between Card View and List View.

### Layout 

This page opens by default in the Card View which is a grid of items.  There is a gridWidth class variable in this component which determines how many columns are in each row of the grid (set to 3).  I have not spent a lot of time on styling this grid as I have focused more on how it looks in Ionic Lab, which displays only one Card per row due to size constraints.
  * List View can be toggled by clicking the right-most button at the top of the page.  This switches the view to a simple ion-list.
  * If a user is logged in to the application and have set the Default View Type as List View in the User Settings area, this page will open in List View.  The view type can still be toggled by using the button on the page, but the setting will not persist unless changed again in the User Settings.

### Infinite Scroll

I have implemented the Ionic Infinite Scroll element on this page.  When this page loads in Card View, only 12 items will be displayed and 12 more will load once the user scrolls down to near the end of the list.

This feature does not function exactly as intended since the images are slow to load.

#### Card View - WildflowerCardPage

Card View uses multiple instances of WildflowerCardPage components (technically not an Ionic Page) to display each wildflower and its default image.  Each instance is passed a Wildflower object in an attribute directive by using the Input() decorator.

##### Summary Pipe

This component uses the custom SummaryPipe to trim the text in each card and append '...' to the end.  This is the only place in the application that this custom pipe is used.  The pipe is applied to the wildflower.plantFeatures string property and passed the parameter 50, which limits the text to 50 characters, plus the additional '...'.

##### ThumbnailPipe

This component also uses the custom ThumbnailPipe to display a thumbnail of the default image in the card.  I created this pipe because I did not want the full size images to load in the list due to both the performance and network impact it would incur.

Since I have used Imgur to host the images, they offer a nice feature where a single character can be inserted into the image URL to return a thumbnail of the image, e.g. http://i.imgur.com/5jrC17L.jpg would become http://i.imgur.com/5jrC17Ls.jpg for a small thumbnail or http://i.imgur.com/5jrC17Lm.jpg for a medium thumbnail.

This pipe is applied to the defaultImage.link in the src attribute of the card image and passed the parameter 's' for a small thumbnail.
I have also applied a hover style to WildflowerCardPage which is only noticeable in the standard browser view.

## WildFlowerDetailPage

This page is navigated to when a user clicks on any item in either Card View or List View and it gives a full view of the selected item.  

### ImageSlider

I have used an image slider here, since some wildflowers have more than one related image.  The image slider has a blue bar at the top which indicates whether more images are available and they can be viewed by swiping left on the slider.

Again, I have not spent a lot of time styling this element and some whitespace can be visible because of different image aspect ratios.

#### BrowserTab - Ionic Native Component

Clicking on any image in the ImageSlider will open the image in a new browser tab.  I have tested this functionality with success by running the application using the command:
     
      ionic cordova run browser

If Cordova is not available, I have handled this error by printing a simple message to the console:
      
      cordova_not_available

Go To [Demonstration](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Demonstration)