# Event creation

As no ACL is handled right now, every user has the ability to create an Event. As part of the Event creation form, a user needs to fill in the title, address and few other details as mentioned in the screen shot including marking the location where the Event is going to take place. Marking the place on the Event creation form ensures that in the view event details page, we are able to render the Google Map and show the location which will help uses to locate.

![Event creation](https://d1067y8t86k9le.cloudfront.net/wp-content/uploads/2017/09/22074132/Screen-Shot-2017-09-22-at-7.40.42-AM.png)

The selection of location through Google Maps is a Vue.js component which is also re-used in user's profile page to select his preferred location.