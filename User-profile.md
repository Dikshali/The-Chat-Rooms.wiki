# **User profile**
This page displays users details like:
* First/Last name
* Gender
* User Profile image 
* City

Logged in user can edit and update their profile information. 
A user can also be able to view a list of users in the system and can view the profile information provided by other users.

## Implementation
**Firebase Database and Firebase Storage**
* A fragment is used to display the Profile details
* With the UID of the current user, the details are fetched from the Firebase database and Profile image from Firebase storage.

## Data Design
* `userProfiles` child is created in Firebase Database. 
* `UID` of the users as key is created under `userProfiles` to store users details under it. 