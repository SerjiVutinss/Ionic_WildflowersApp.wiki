Welcome to the MobileAppProject_10023036 wiki!

Contents:
 * Introduction (this page)
 * [Notable Features and Decisions](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Notable-Features)
 * [Application Structure](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Application-Structure)
 * [Underlying Firebase Data](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Underlying-Firebase-Data)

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

Go to next page - [Notable Features and Decisions](https://github.com/SerjiVutinss/MobileAppProject_10023036/wiki/Notable-Features)