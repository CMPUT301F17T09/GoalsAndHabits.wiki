## Habits:
| UC 01.01 |    |
|------|---------|
| Name | CreateNewHabit |
| Participating Actors | User |
| Goal | User creates a new habit with title, reason, and date to start. |
| Trigger | User selects create new habit option. |
| Precondition | User knows desired title, reason, and date. |
| Postcondition | On success, a new habit is created |
| Constraints | Title should be no more than 20 characters, and reason should be no more than 30 characters. |
| Related Artifacts | US 01.01.01, US 01.06.01 |
| **Basic Flow** | |
| 1 | App prompts user for new habit information. |
| 2 | User inputs new habit information. |
| **Exceptions** | |
| 2 | If given inputs are not valid, display error message and re-prompt the user. |

| UC 01.02 |    |
|------|---------|
| Name | CreateNewHabitPlan |
| Participating Actors | User |
| Goal | User creates a new weekly plan for a habit. |
| Trigger | User selects create new habit plan option. |
| Precondition | User has selected a habit and knows which days of the week they want it to occur on. |
| Postcondition | On success, a new weekly plan is created and associated with the selected habit |
| Extends | UC 01.01 |
| Related Artifacts | US 01.02.01 |
| **Basic Flow** | |
| 1 | App prompts User to select days of the week. |
| 2 | User selects days of the week. |
| **Exceptions** | |
| 2 | If no days are selected, do not update habit item. |

| UC 01.03 |  |
|---|---|
| Name | ViewHabitDetails |
| Participating Actors | User |
| Goal | User views a specified habit's title, reason, date to start, and any other values related to that habit. |
| Trigger | User selects view habit option. |
| Precondition | A habit has been created and selected by the User. |
| Postcondition | On success, the user is presented with a detailed overview of the specified habit's values. |
| Related Artifacts | US 01.03.01|
| **Basic Flow** | |
| 1 | App displays habit with full details. |
| **Exceptions** | |
| | |

| UC 01.04 |  |
|---|---|
| Name | DeleteHabit |
| Participating Actors | User |
| Goal | User deletes a specified habit. |
| Trigger | User selects delete habit option. |
| Precondition | A habit was created and the User knows which habit they want to delete. |
| Postcondition | On success, the specified habit is deleted. |
| Extends | UC 1.03 |
| Related Artifacts | US 01.05.01 |
| **Basic Flow** | |
| 1 | App closes habit view if open. |
| 2 | App notifies User of successful deletion. |
| **Exceptions** | |
| 2 | If delete is not successful, send error message. |

| UC 01.05 |  |
|---|---|
| Name | EditHabit |
| Participating Actors | User |
| Goal | User edits the title, reason, date, or other value of a specified habit. |
| Trigger | User selects edit habit option. |
| Precondition | A habit has been created and the User knows which values to change. |
| Postcondition | On success, the value the user selected is changed and saved. |
| Extends | UC 1.03|
| Related Artifacts | US 01.04.01 |
| **Basic Flow** | |
| 1 | App prompts user for new information. |
| 2 | User inputs new information. |
| 3 | App displays habit with new information. |
| **Exceptions** | |
| 2a | If fields are left unchanged do not update habit. |
| 2b | If fields are invalid display error message and re-prompt User. |

| UC 01.06 |  |
|---|---|
| Name | ViewHabitList |
| Participating Actors | User |
| Goal | User views a list of their habits for the day. |
| Trigger | On app start or on menu selection. |
| Precondition | At least 1 habit has been created and saved. |
| Postcondition | On success, all habits for the day are displayed in a scrollable list. On failure, display an empty screen with a message to the user.|
| Related Artifacts | US 01.07.01 |
| **Basic Flow** | |
| 1 | App displays list of all habits for the day. |
| **Exceptions** | |
| 1 | If there are no habits for the day display empty screen with a message to the user. |

| UC 01.07 |  |
|---|---|
| Name | ViewHabitStats |
| Participating Actors | User |
| Goal | User views a statistical and visual representation of how closely they are following a particular habit type. |
| Trigger | User selects view habit status option. |
| Precondition | A habit has been created and selected by the User. |
| Postcondition | On success, the user is presented with some visuals and statistics relating to their completion of the habit. |
| Extends | UC 1.03 |
| Related Artifacts | US 01.08.01|
| **Basic Flow** | |
| 1 | App displays statistics and visuals correlating to the selected habit. |
| **Exceptions** | |
| | |

## Habit Events:
| UC 02.01 |  |
|---|---|
| Name | CreateHabitEvent |
| Participating Actors | User |
| Goal | A habit event is added to the user's habit history. |
| Trigger | User selects add habit event option after completing a habit. |
| Precondition | After a user completes a habit they have created, this option becomes available. |
| Postcondition | On success, a habit event is created and stored in the user's habit history containing the completed habit's title, reason, date completed, optional comment, and any other relevant values. |
| Constraints | Comment should be no more than 20 characters | 
| Related Artifacts | US 02.01.01 |
| **Basic Flow** | |
| 1 | App prompts User if they would like to add a comment. |
| 2 | User selects yes option. |
| 3 | App prompts User for comment. |
| 4 | User inputs desired comment. |
| 5 | App displays newly created habit event. |
| **Exceptions** | |
| 2 | If user selects no option, add no comment to the habit event and skip to 5. |
| 4a | If comment field is empty, add no comment to the habit event. |
| 4b | If comment field is invalid, display error message and re-prompt User. |

| UC 02.02 |  |
|---|---|
| Name | ViewHabitEventDetails |
| Participating Actors | User |
| Goal | User views a specified habit event's details. |
| Trigger | User selects view habit event option. |
| Precondition | A habit event has been saved to the user's history and has been selected by the user |
| Postcondition | On success, the user is presented with a detailed overview of the selected habit event's values. |
| Related Artifacts | US 02.04.01 |
| **Basic Flow** | |
| 1 | App displays habit event and all of it's details. |
| **Exceptions** | |
| | |

| UC 02.03 |  |
|---|---|
| Name | DeleteHabitEvent |
| Participating Actors | User |
| Goal | A habit event is deleted from the user's habit history. |
| Trigger | User selects delete habit event option. |
| Precondition | User knows the title or date of the habit event they wish to delete. |
| Postcondition | On success, the specified habit event is removed from the user's habit history. |
| Extends | UC 02.02 |
| Related Artifacts | US 02.06.01 |
| **Basic Flow** | |
| 1 | App closes habit event view if open. |
| 2 | App displays successful delete message to User. |
| **Exceptions** | |
| 2 | If delete is not successful, display error message to the User. |

| UC 02.04 |  |
|---|---|
| Name | EditHabitEvent |
| Participating Actors | User |
| Goal | User edits the title, comment, date, and any other value of a habit event. |
| Trigger | User clicks on an edit button associated with the event they would like to change. |
| Precondition | A habit event has been saved to the user's history and they have selected an event to change. |
| Postcondition | On success, the values of the habit event are updated to the newly specified values. |
| Extends | UC 02.02 |
| Related Artifacts | US 02.05.01 |
| **Basic Flow** | |
| 1 | App prompts User for new habit event information. |
| 2 | User inputs new habit event information. |
| 3 | App displays habit event with new information. |
| **Exceptions** | |
| 2a | If fields are left unchanged, make no changes to the habit event. |
| 2b | If fields are invalid, display error message and re-prompt User. |

| UC 02.05 |  |
|---|---|
| Name | AddPhotoHabitEvent |
| Participating Actors | User |
| Goal | User should be able to attach a photo to their habit event. |
| Trigger | When creating a new habit event a prompt/button should appear so the user can add an optional picture. Should occur when the user edits the habit event as well.|
| Precondition | A habit has been completed and the user wishes to add the event to their history. |
| Postcondition | On success, a photo is taken using the camera or from the phone's library and it is saved to the specified habit event. |
| Constraints | Image should be under 65536 bytes in size |
| Related Artifacts | US 02.03.01, US 02.07.01 |
| **Basic Flow** | |
| 1 | App prompts User if they would like to add a photo to the habit event. |
| 2 | User selects yes option. |
| 3 | App prompts User to select a photo from their phone's library. |
| 4 | User selects a photo they wish to add. |
| 5 | App displays habit event with all of its details. |
| **Exceptions** | |
| 2 | If User selects no option, make no changes to the habit event and skip to 5. |
| 4a | If no photo is selected, make no changes to the habit event. |
| 4b | If photo is too large or otherwise invalid, display error message and re-prompt User. |

## Habit History:
| UC 03.01 |  |
|---|---|
| Name | ViewHabitHistory |
| Participating Actors | User |
| Goal | User should be able to view a list of their habit history in reverse chronological order (newest first). |
| Trigger | User clicks on a menu button that is associated with their history. |
| Precondition | User has had some habits occur. |
| Postcondition | On success, a scrollable list of all their previous habits is displayed. On failure, display an empty screen with a message to the user. |
| Related Artifacts | US 04.01.01 |
| **Basic Flow** | |
| 1 | App displays a list of the User's habit history. |
| **Exceptions** | |
| 1 | If the user has no habits in their history, display an empty screen with a message to the User. |

| UC 03.02 |  |
|---|---|
| Name | FilterHabitHistory |
| Participating Actors | User |
| Goal | User should be able to filter the list of their habit history with some keywords. |
| Trigger | User has selected filter habit history list option. |
| Precondition | The User has navigated to the screen displaying their habit history. |
| Postcondition | On success, only the habits matching the search terms should be displayed in a list to the user. On failure, display an empty screen with a message to the user. |
| Extends | UC 03.01 |
| Related Artifacts | US 04.02.01 |
| **Basic Flow** | |
| 1-1 | App prompts User to select filtering criteria. |
| 1-2 | User selects a filter by type of habit option. |
| 1-3 | App prompts User for type of habit to filter by. |
| 1-4 | User selects type of habit to filter by. |
| 1-5 | App displays list of matching habits. |
| | |
| 2-1 | App prompts User to select filtering criteria. |
| 2-2 | User selects a filter by comment field option. |
| 2-3 | App prompts User for comment to filter by. |
| 2-4 | User inputs comment to filter by. |
| 2-5 | App displays list of matching habits. |
| **Exceptions** | |
| 1-4 | If no type is selected, do not filter habit history list. |
| 1-5 | If no matching habits, display an empty list with a message to the User. |
| 2-4a | If no comment is entered, do not filter habit history list. |
| 2-4b | If search terms are invalid, display error message and re-prompt User. |
| 2-5 | If no matching habits, display an empty list with a message to the User. |

## Profile:
| UC 04.01 |  |
|---|---|
| Name | ProfileCreation |
| Participating Actors | User |
| Goal | User should have a unique profile key assigned to them. |
| Trigger | On first start of app. |
| Precondition | None. |
| Postcondition | On success, a unique profile key is made for the user. |
| Related Artifacts | US 03.01.01 |
| **Basic Flow** | |
| 1 | App generates profile key for User. |
| **Exceptions** | |
| 1 | If key matches that of another User, attempts to create a different key. |

## Habit Following and Sharing:
| UC 05.01 |  |
|---|---|
| Name | RequestFollow |
| Participating Actors | User A, User B |
| Goal | User A should be able to send a follow request to User B. |
| Trigger | User A selects send follow request option. |
| Precondition | User A knows the profile key of User B. |
| Postcondition | User B should receive a follow request from User A. |
| Related Artifacts | US 05.01.01 |
| **Basic Flow** | |
| 1 | App prompts User for profile key of User B. |
| 2 | User inputs profile key. |
| 3 | App displays successful sent message to User A. |
| **Exceptions** | |
| 2 | If key is invalid, display error message and re-prompt User. |
| 3 | If follow request is not sent, display error message to User. |

| UC 05.02 |  |
|---|---|
| Name | GrantFollowRequest |
| Participating Actors | User A, User B |
| Goal | User A should be able to accept a follow request from User B. |
| Trigger | User A selects accept follower option. |
| Precondition | User B should have sent a request to User A. |
| Postcondition | User B should be added to User A's followers. |
| Related Artifacts | US 05.02.01 |
| **Basic Flow** | |
| 1 | App prompts User A to accept follow request. |
| 2 | User A selects accept option. |
| 3 | App notifies User B that follow request has been accepted. |
| **Exceptions** | |
| 3 | If User A selects no option, do not notify User B. |

| UC 05.03 |  |
|---|---|
| Name | ViewFollowing |
| Participating Actors | User |
| Goal | User should be able to view a list of the habits from all of the people they follow. |
| Trigger | On menu selection. |
| Precondition | User is following another User. |
| Postcondition | On success, displays a list of habits from followed users ordered by participant identifier then habit title. On failure, display an empty screen with a message to the user. |
| Related Artifacts | US 05.03.01 |
| **Basic Flow** | |
| 1 | App displays sorted list of habits from followed Users.|
| **Exceptions** | |
| 1a | If User is not following anyone, display an empty screen with a message to the User. |
| 1b | If followed users do not have any habits, display an empty screen with a message to the User. | 

## Geolocation and Maps:
| UC 06.01 |  |
|---|---|
| Name | AddLocationHabitEvent |
| Participating Actors | User |
| Goal | User should be able to add their current location to a habit event. |
| Trigger | Upon creation of a new habit event or editing a habit event. |
| Precondition | The User must have GPS and location services activated on their phone as well as habit event they wish to update. |
| Postcondition | The habit event should now list the new location. |
| Extends | UC 02.01, UC 02.04 |
| Related Artifacts | US 06.01.01 |
| **Basic Flow** | |
| 1 | App prompts User if they would like to add their current location to the habit event. |
| 2 | User selects yes option. |
| 3 | App displays habit event and all of its relevant information. |
| **Exceptions** | |
| 2 | If User selects no option, do not make any changes to the habit event. |

| UC 06.02 |  |
|---|---|
| Name | ViewMapHabitEvents |
| Participating Actors | User |
| Goal | User should be able to view a Map that displays the locations of their habit events. |
| Trigger | On menu selection. |
| Precondition | User should have some habits with a location. |
| Postcondition | On success, a map displaying the locations of all the user's habit events is displayed. |
| Related Artifacts | US 06.02.01 |
| **Basic Flow** | |
| 1 | App displays zoomed out map showing locations of all habit events. |
| **Exceptions** | |
| 1 | If there are no locations, display a map of the area around the user's last known location. |

| UC 06.03 |  |
|---|---|
| Name | ViewMapFollowerEvents |
| Participating Actors | User |
| Goal | User should be able to view the locations of habit events from users that they follow. |
| Trigger | User clicks on display follower locations button from map screen. |
| Precondition | User should be following some users with habits that have locations. |
| Postcondition | On success, a map displaying the locations of all the habits from the people the user is following is shown. The locations of the followed people appear as a different color. |
| Extends | UC 06.02 |
| Related Artifacts | US 06.03.01 |
| **Basic Flow** | |
| 1 | App prompts User for which followed user locations to display. |
| 2 | User selects followed users. |
| 3 | App displays map showing locations of habits from selected users. |
| **Exceptions** | |
| 2 | If User does not select any users, do not display location of any followed users. |
| 3 | If selected users do not have any locations, do not make any changes to the map screen. |

| UC 06.04 |  |
|---|---|
| Name | HighlightNearbyHabitEvents |
| Participating Actors | User |
| Goal | User should be able to display a map showing all events from themselves and users they follow that are in a 5km radius of their current location. |
| Trigger | User clicks on display nearby events button from map screen. |
| Precondition | User should have GPS and location services turned on. User should be following some people with habits that have locations. User should have some habits that have locations. |
| Postcondition | On success, a map displaying a 5km radius from the current location as well as any events inside that radius is displayed. |
| Extends | UC 06.02 |
| Related Artifacts | US 06.04.01 |
| **Basic Flow** | |
| 1 | App displays a map showing 5km radius from current location as well as any habits in that radius. |
| **Exceptions** | |
| 1 | If there are no habits in the radius, show only the 5km radius. |

## Offline Behaviour:
| UC 07.01 |  |
|---|---|
| Name | SynchOfflineChanges |
| Participating Actors | User |
| Goal | User should be able to add/edit/delete habits/events offline and sync them to the server once connection is established.  |
| Trigger | Connection to the server. |
| Precondition | A local file containing any offline changes. A server containing some version of the habits/events. |
| Postcondition | The information on the server is synced up to information in the local file. |
| Related Artifacts | US 07.01.01 |
| **Basic Flow** | |
| 1 | App notifies User when they are offline. |
| 2 | User makes some changes while offline. |
| 3 | App detects an internet connection and notifies User that a sync is in progress. |
| 4 | App notifies User when the sync is successful. | 
| **Exceptions** | |
| 4 | If sync fails, notify User, wait for a period, and then try again. |