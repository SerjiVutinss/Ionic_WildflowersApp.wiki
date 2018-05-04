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