# OnTheSpot
A spontaneous hangout app where users can add friends and send them an invite to a hangout (e.g. ice cream at Fosselman's in one hour). They can set a hard cap on how many people can go, and everyone who is invited can RSVP to fill up that cap and see everyone else who RSVP'd.
​
## Audience
Target audience is young people (likely students) who find themselves wanting to spontaneously hang out with their friends but not knowing who is free.

Example: It's 5:30 PM and I want to get a meal with some friends but have made no plans because I'm a teenager and don't think ahead. So I individually message 4 different people, hoping that some of them might be down. Turns out all of them are busy or don't reply, so I message more 5 more friends. All of them are down, but I only have 4 spaces in my car, so I have to reply to the last one to say that the space has filled up. Also turns out Joe and Amy, who have already said yes, don't want to hang out with each other, so one of them bails. With OnTheSpot, all I have to do is blast out an invite and wait for people to RSVP.

## Experience
A user opens the app when they want to ask some friends to hang out. On the home page, they can see hangouts that they have created or have been invited to. They can also tap the "New Hangout" button, which will redirect to the "New Hangout" view. They can then fill in the hangout name, e.g. "Rock-climbing at 5:00" and the max number of people, select the friends they want to invite, and send the invite.
​
# Technical
## Models
- `User` model: 
  - `UID: String`
  - `DisplayName: String`
  - `Email: String`
  - `PhotoURL: String` 
- `Hangout` model: 
  - `Name: String`
  - `MaxCap: Number`
​
## Views
Home Page (hangoutsTableView) view, Contacts view, New Hangout view.
​
## Controllers
- `HangoutsTableViewController` 
- `DisplayHangoutViewController`
- `LoginViewController`
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
* Set up the home page 
  * Design HangoutsTableViewCell
  * Flesh out HangoutsTableViewController
* Set up New Hangout View
* Implement Core Data
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- task 1
- task 2
- task 3
- [...]
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1
- task 2
- task 3
- [...]