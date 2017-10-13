## Habits:
| UC 01.01.01 |    |
|------|---------|
| Name | CreateNewHabit |
| Participating Actors | User |
| Goal | User creates a new habit with title, reason, and date to start. |
| Trigger | User taps 'create new habit' button |
| Precondition | User knows desired title, reason, and date. |
| Postcondition | On success, a new habit is created |

| UC 01.02.01 |  |
|---|---|
| Name | ViewHabitDetails |
| Participating Actors | User |
| Goal | User views a specified habit's title, reason, date to start, and any other values related to that habit. |
| Trigger | User taps a 'view/edit habit' button associated with the specified habit. |
| Precondition | A habit has been created and selected by the User. |
| Postcondition | On success, the user is presented with a detailed overview of the specified habit's values. |

| UC 01.03.01 |  |
|---|---|
| Name | DeleteHabit |
| Participating Actors | User |
| Goal | User deletes a specified habit. |
| Trigger | User taps 'delete' button associated with the specified habit. |
| Precondition | A habit was created and the User knows which habit they want to delete. |
| Postcondition | On success, the specified habit is deleted. |

| UC 01.04.01 |  |
|---|---|
| Name | EditHabit |
| Participating Actors | User |
| Goal | User edits the title, reason, date, or other value of a specified habit. |
| Trigger | User taps 'view/edit habit' button associated with the specified habit, then taps an edit button associated with the specific value of the habit they wish to change. |
| Precondition | A habit has been created and the User knows which values to change. |
| Postcondition | On success, the value the user selected is changed and saved. |

| UC 01.05.01 |  |
|---|---|
| Name | ViewHabitList |
| Participating Actors | User |
| Goal | User views a list of their habits for the day. |
| Trigger | On app start or on menu selection. |
| Precondition | At least 1 habit has been created and saved. |
| Postcondition | On success, all habits for the day are displayed in a scrollable list. On failure, display an empty screen with a message to the user.|

## Habit Events:
| UC 02.01.01 |  |
|---|---|
| Name | CreateHabitEvent |
| Participating Actors | User |
| Goal | A habit event is added to the user's habit history. |
| Trigger | User taps 'yes' on a confirmation dialogue asking if they'd like this habit to be added to their history. |
| Precondition | After a user completes a habit they have created, this option becomes available. |
| Postcondition | On success, a habit event is created and stored in the user's habit history containing the completed habit's title, reason, date completed, optional comment, and any other relevant values. |

| UC 02.02.01 |  |
|---|---|
| Name | DeleteHabitEvent |
| Participating Actors | User |
| Goal | A habit event is deleted from the user's habit history. |
| Trigger | User taps 'delete' button associated with a specific habit event. |
| Precondition | User knows the title or date of the habit event they wish to delete. |
| Postcondition | On success, the specified habit event is removed from the user's habit history. |

| UC 02.03.01 |  |
|---|---|
| Name | ViewHabitEventDetails |
| Participating Actors | User |
| Goal | User views a specified habit event's details. |
| Trigger | User taps on the desired habit event or a button associated to it. |
| Precondition | A habit event has been saved to the user's history and has been selected by the user |
| Postcondition | On success, the user is presented with a detailed overview of the selected habit event's values. |

| UC 02.04.01 |  |
|---|---|
| Name | EditHabitEvent |
| Participating Actors | User |
| Goal | User edits the title, comment, date, and any other value of a habit event. |
| Trigger | User clicks on an edit button associated with the event they would like to change. |
| Precondition | A habit event has been saved to the user's history and they have selected an event to change. |
| Postcondition | On success, the values of the habit event are updated to the newly specified values. |
.
| UC 02.05.01 |  |
|---|---|
| Name | AddPhotoHabitEvent |
| Participating Actors | User |
| Goal | User should be able to attach a photo to their habit event. |
| Trigger | When creating a new habit event a prompt/button should appear so the user can add an optional picture. Should occur when the user edits the habit event as well.|
| Precondition | A habit has been completed and the user wishes to add the event to their history. |
| Postcondition | On success, a photo is taken using the camera or from the phone's library and it is saved to the specified habit event. |

## Habit History:
| UC 03.01.01 |  |
|---|---|
| Name | ViewHabitHistory |
| Participating Actors | User |
| Goal | User should be able to view a list of their habit history in reverse chronological order (newest first). |
| Trigger | User clicks on a menu button that is associated with their history. |
| Precondition | User has had some habits occur. |
| Postcondition | On success, a scrollable list of all their previous habits is displayed. On failure, display an empty screen with a message to the user. |

| UC 03.02.01 |  |
|---|---|
| Name | FilterHabitHistory |
| Participating Actors | User |
| Goal | User should be able to filter the list of their habit history with some keywords. |
| Trigger | A search bar should be filled with the keyword to filter by and a drop down menu should select what to filter through (title, comment, etc.). The User should have to click a button to initiate the search. |
| Precondition | The User has navigated to the screen displaying their habit history. |
| Postcondition | On success, only the habits matching the search terms should be displayed in a list to the user. On failure, display an empty screen with a message to the user. |

## Profile:
| UC 04.01.01 |  |
|---|---|
| Name | ProfileSignup |
| Participating Actors | User |
| Goal | User should be able to create a unique profile with a unique profile name. |
| Trigger | On first start of app, or on click of sign-up button. |
| Precondition | User has an email address not already linked to an account as well as a password and unique username. |
| Postcondition | On success, a unique profile is made for the user. |

| UC 04.02.01 |  |
|---|---|
| Name | ProfileLogin |
| Participating Actors | User |
| Goal | User should be log in to their unique account. |
| Trigger | On app start or click of log-in button. |
| Precondition | User should have a profile set-up and should not be currently signed into any profile. |
| Postcondition | On success, user should be logged in to their profile. |

| UC 04.03.01 |  |
|---|---|
| Name | ProfileView |
| Participating Actors | User |
| Goal | User should be able to view the details of their own profile and the profile of others. |
| Trigger | On click of view profile button. |
| Precondition | User should have a profile set-up or be selecting a profile that is already set up. |
| Postcondition | On success, the details of the profile should be displayed. |

| UC 04.04.01 |  |
|---|---|
| Name | ProfileEdit |
| Participating Actors | User |
| Goal | User should be able to edit the details of their account. |
| Trigger | On click of edit profile button. |
| Precondition | User should have a profile set-up and should know what they want to change. |
| Postcondition | On success, the new profile details should be saved. |

## Habit Following and Sharing:

| UC 05.01.01 |  |
|---|---|
| Name | ProfileSearch |
| Participating Actors | User A, User B |
| Goal | User A should be to search for User B. |
| Trigger | User A clicks on a profile search button and inputs a keyword to search for User B. |
| Precondition | User A has a profile already set up.|
| Postcondition | On success, returns a list of profiles associated with the keyword. On failure, returns an empty screen and message to the user. |

| UC 05.02.01 |  |
|---|---|
| Name | RequestFollow |
| Participating Actors | User A, User B |
| Goal | User A should be able to send a follow request to User B. |
| Trigger | User A clicks on a send request button and enters in User B's username. They may also click on a follow request button associated with User B's username. |
| Precondition | User A and B should have profiles already established. |
| Postcondition | User B should receive a follow request from User A. This should appear as a notification to User B and appear in their profile for accepting. |

| UC 05.03.01 |  |
|---|---|
| Name | GrantFollowRequest |
| Participating Actors | User A, User B |
| Goal | User A should be able to accept a follow request from User B. |
| Trigger | User A clicks on 'OK' button in request dialog. |
| Precondition | User A and B should have profiles already established, and User B should have sent a request to User A. |
| Postcondition | User B should be added to User A's followers. User B should be now be able to view the statuses of User A's Habits. |

| UC 05.04.01 |  |
|---|---|
| Name | ViewFollowing |
| Participating Actors | User |
| Goal | User should be able to view a list of the habits from all of the people they follow. |
| Trigger | On menu selection. |
| Precondition | User is following another User. |
| Postcondition | On success, displays a list of habits from followed users ordered by participant identifier then habit title. On failure, display an empty screen with a message to the user. |

## Geolocation and Maps:
| UC 06.01.01 |  |
|---|---|
| Name | AddLocationHabitEvent |
| Participating Actors | User |
| Goal | User should be able to add their current location to a habit event. |
| Trigger | Upon creation of a new habit event or editing a habit event. |
| Precondition | The User must have GPS and location services activated on their phone as well as habit event they wish to update. |
| Postcondition | The habit event should now list the new location. |

| UC 06.02.01 |  |
|---|---|
| Name | ViewMapHabitEvents |
| Participating Actors | User |
| Goal | User should be able to view a Map that displays the locations of their habit events. |
| Trigger | On menu selection. |
| Precondition | User should have some habits with a location. |
| Postcondition | On success, a map displaying the locations of all the user's habit events is displayed. |

| UC 06.03.01 |  |
|---|---|
| Name | ViewMapFollowerEvents |
| Participating Actors | User |
| Goal | User should be able to view the locations of habit events from users that they follow. |
| Trigger | User clicks on display follower locations button from map screen. |
| Precondition | User should be following some users with habits that have locations. |
| Postcondition | On success, a map displaying the locations of all the habits from the people the user is following is shown. The locations of the followed people appear as a different color. |

| UC 06.03.01 |  |
|---|---|
| Name | HighlightNearbyHabitEvents |
| Participating Actors | User |
| Goal | User should be able to display a map showing all events from themselves and users they follow that are in a 5km radius of their current location. |
| Trigger | User clicks on display nearby events button from map screen. |
| Precondition | User should have GPS and location services turned on. User should be following some people with habits that have locations. User should have some habits that have locations. |
| Postcondition | On success, a map displaying a 5km radius from the current location as well as any events inside that radius is displayed. |

## Offline Behaviour
| UC 07.01.01 |  |
|---|---|
| Name | SynchOfflineChanges |
| Participating Actors | User |
| Goal | User should be able to add/edit/delete habits/events offline and sync them to the server once connection is established.  |
| Trigger | Connection to the server. |
| Precondition | A local file containing any offline changes. A server containing some version of the habits/events. |
| Postcondition | The information on the server is synced up to information in the local file. |