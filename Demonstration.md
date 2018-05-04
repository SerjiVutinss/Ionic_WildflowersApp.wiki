# Application Demonstration

**The Home Page** - In the top right is the menu button and along the bottom is the button to navigate to the WildflowersPage.

![Home Page](https://i.imgur.com/tNb225A.png)


***

**The Menu** - The menu can be seen in the background.  This is the popover message which is displayed when a user tries to access the User Settings page without having logged in.

![Menu](https://i.imgur.com/w8yldnC.png)


***

**The Login Page** - The email and password fields have been populated.  

Notice that the email field has turned green indicating that a valid email address has been entered.  Also of note is that the LOG IN button only becomes active once a valid email address has been entered and something has been entered in the password field.

![Menu](https://i.imgur.com/sosyJ2N.png)


***

**The User Settings Page** - This is the User Settings page for a logged in user.  It can be seen that all values are default values.  It should be noted that the only setting on this page that is actually used elsewhere in the application is the Default View Type setting.

![UserPage](https://i.imgur.com/CVPhxfN.png)

***

**The Wildflowers Page Card View** - This is the Wildflowers page in Card View.  

The three buttons at the top of the page are from left to right: Sort, Filter and Switch View.

The text in each card represents, from top to bottom, the Common Name, Scientific Name and Plant Features attributes of each Wildflower object.  The Thumbnail Pipe is used to display each image and the Summary Pipe is used to trim the Plant Features text to a reasonable size.

The items on this page are sorted by ascending by Common Name when the page is opened.

Clicking or tapping on any item will open that item in the Wildflower Detail page.

![WildflowersPage_CardView](https://i.imgur.com/ldPXXIz.png)

***

**The Wildflowers Page List View** - This is the Wildflowers page in List View.  The text in each card represents, from left to right, the Common Name and Scientific Name of each Wildflower object.

Similar to the Card View, clicking or tapping on any item will open that item in the Wildflower Detail page.

![WildflowersPage_ListView](https://i.imgur.com/LqoS9yY.png)

***

**The Wildflowers Page Sort Action Sheet** - The sort action sheet displayed over the wildflowers page.  Four sort types are available and the list is always sorted by Common Name ascending by default.

Selecting any option on the action sheet or tapping outside the action sheet will close it.

![WildflowersPage_Sort](https://i.imgur.com/jujHIYZ.png)

***

**The Wildflowers Page Filter Popover** - The filter popover displayed over the wildflowers page.  The text 'orchid' can be seen inside the popover's text box along with the filter button.

Tapping the filter button will filter the items on the wildflowers page according to their Common Name attribute and close the popover.  The popover can also be closed without attempting to apply any filter by simply tapping outside of it.

![WildflowersPage_Filter](https://i.imgur.com/2zUrZYV.png)

***

**The Wildflowers Page Filtered** - The wildflowers page filtered by the string 'orchid'.  Notice that the filter button has now turned red, indicating that pressing the button now will remove any filter applied.

![WildflowersPage_Filtered](https://i.imgur.com/Zf2t3hh.png)

***

**The Wildflower Detail Page ** - The wildflowers detail page displaying a wildflower and its details.

Notice that this particular wildflower has three related images and is currently displaying the second of these images, indicated by the blue bar at the top of the image slider.

![WildflowerDetailPage](https://i.imgur.com/c1lhaGS.png)

***

Go To [Underlying Data](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Underlying-Firebase-Data)