# Wildflowers of Ireland (Ionic + Firebase)

## Introduction

This is my project for the Mobile Applications Development module of my Software Development (Year 2) college course.  The project needed to fulfill a number of specifications which I will go through in the Specification section of this wiki.

## Overview

I have created an Ionic application which utilises Firebase and Firebase authentication using [AngularFire2](https://github.com/angular/angularfire2), the official library for Angular and Firebase.  The application was created using a blank Ionic template and expanded from there.

### Background

My application is based on data compiled last summer by a third party as part of their horticultural project.  I was initially given this data in two spreadsheets and uploaded this data to Firebase using a C# application.

## Required Features Specification

In this section I will give an overview of each feature which was required to fulfill the project spec.  In each point, I have included one example of where that particular was implemented.  Some features have been implemented more than once and I will be going into more detail on each component of the application later.

1. The built-in Data Binding properties – e.g. interpolation, two-way data binding.
    * This is a basic feature and is used throughout the application.  The best example of this is in the User Settings section of the application, where a text input field and radio button groups are used.

2. A NavController - At some point your app must navigate between views.
    * From the Home Page, navigating to the Wildlowers Page is an example of this where lazy loading is used.  Additionally, navigating to the Wildflower detail page from the Wildflowers page is another example and in this case a NavParam is used to pass the object into the view.

3. Ionic Native/Cordova plugin.
    * I have used the Browser Tab plugin in the WildflowerDetailPage.  Once an image in the ImageSlider is tapped/clicked on, this image will open in a new browser tab. ('ionic cordova run browser' command is needed to demonstrate this funcionality - if an error is encountered, a message is printed to the console)

4. Read JSON Data from an external URL.
    * Firebase is used through the use of the providers found in src/providers/wildflowers and src/providers/wildflowers/af-auth folders.  These providers retrieve Firebase database data and handle the user authentication.

5. Data Persistence.
    * Ionic Storage provider is used in the UserPage where user preferences can be set and also in the WildflowersPage where some of these preferences are retrieved and used.

6. The App must be structured in standard, organised and consistent fashion.
    * I have tried to keep the code and folder structure as tidy and DRY as possible.  A notable example is the src/pages/wildflower-pages folder where I have grouped most of the Wildflower functionality together, with the exception of the providers.

7. There must be a comment for each non-obvious line of code you add to the project.
    * Code is heavily commented across the application.
    * I have also tried to adhere to Typescript (and VSCode) commenting standards across the application, e.g. using @param and @return so method purpose will be obvious when the cursor is moved over them any where they are called in the application.

## Notable Features and Decisions

1. I have used Firebase as my backend instead of a standard JSON API.  I decided on this approach as I would like to learn more about Firebase since it is a realtime database and I would like to use it in future applications where the realtime support is utilised better.

2. Local user settings which are linked to the logged in Firebase user.  I have implemented the ability for a user to save the default view which they would like to see when they open the WildflowersPage.  I would have liked to implement a number of other features similar to this but I did not want to bloat the code too much as I am not fully comfortable working with breaking out certain functionality into providers.  
      * A notable example of where this broke down on me is when I tried to break out the Ionic Storage functionality in to one provider which could be used across multiple pages.  This would have allowed me to have a single getUserDetails() method instead of creating this method in both WildflowersPage and UserPage.  The reason I could not work with this solution was due to Promises being returned by the Storage methods and not having a good enough knowledge of Promises.

3. I have used an ActionSheet and a Popover for the Filter and Sort functionality, respectively.  I wanted to implement both to get comfortable with using them even though, aesthetically speaking, a better UX may have been possible using other components.

4. I created a separate provider, wildflower-sort-service.ts for dealing with sorting the array items.  Even though this was not entirely necessary since this service is only used on the WildflowersPage, it allowed me to reduce the code in the WildfowersPage which was getting quite unwieldy.

5. I have used both Input() and Output() decorators even though they may not have necessarily been needed, e.g. a NavParam could have been used instead of the Input() decorator but I wanted to learn as much as possible about various solutions.

6. I have used an Infinite Scroll element in the WildflowersPage component.  This functionality is handled in the doInfinite() method in wildflowers.ts

7. I have used model classes, notably Wildflower.ts and WildflowerImage.ts, to represent the data used in the application.  The returned Firebase records are placed in arrays of these objects which allows for easier access to attributes in Typescript.  I was unsure whether interfaces may be better used here but ultimately decided on using plain classes.

8. I have used the 'next, error, complete' functionality of the subscribe() method to trigger a second database call when one has just completed.  This can be seen in the ngOnInit() method of wildcard-card.ts.

9. I have only done the bare minimum of error handling within the application and as a result, an internet connection must be available for the application to run correctly.  I have looked into how this should be handled but I eventually came to the conclusion that it was outside the scope of the project spec.

10. I had considered using an enum for the sort type but I eventually limited this functionality and did not implement a default sort type based on user settings saved to Storage.
 
In the next section I will go over the overall application structure and design decisions I made while working on the project - [Go To Application Structure](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Application-Structure)