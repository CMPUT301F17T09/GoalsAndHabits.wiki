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
| Goal | User views a list of their habits. Habits for the day are displayed with an alarm icon.|
| Trigger | On app start or on menu selection. |
| Precondition | At least 1 habit has been created and saved. |
| Postcondition | On success, all habits types are displayed. Habit types to completed today are shown with an alarm icon.|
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
| Trigger | User selects add habit event option. |
| Precondition | Habit type is scheduled to be completed today.  |
| Postcondition | On success, a habit event is created and stored in the user's habit history containing the completed habit's title, reason, date completed, optional comment, and any other relevant values. |
| Constraints | Comment should be no more than 20 characters | 
| Related Artifacts | US 02.01.01 |
| **Basic Flow** | |
| 1 | App prompts User for optional comment and date of event|
| 2 | User inputs desired comment. |
| 3 | User inputs date of event. |
| 4 | App displays newly created habit event. |
| **Exceptions** | |
| 2 | If comment field is empty, add no comment to the habit event. |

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
| Trigger | When editing a habit event, user selects add photo option. |
| Precondition | A habit has been created and a user has a photo they want to add to the event. |
| Postcondition | On success, a photo is taken from the phone's library and it is saved to the specified habit event.|
| Constraints | Image should be under 65536 bytes in size |
| Related Artifacts | US 02.03.01, US 02.07.01 |
| **Basic Flow** | |
| 1 | App prompts User for library permission. |
| 2 | App prompts User to select a photo from their phone's library. |
| 3 | User selects a photo they wish to add. |
| 4 | App displays habit event with all of its details. |
| **Exceptions** | |
| 1 | If User denies permissions, do not try to add photo |
| 3 | If no photo is selected, make no changes to the habit event. |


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
| 1-1 | App prompts User to enter filtering criteria, either habit type or comment field. |
| 1-2 | User enters filtering criteria. |
| 1-3 | App displays list of matching habits. |
| **Exceptions** | |
| 1-1 | If no criteria is entered, do not filter habit history list. |
| 1-3 | If no matching habits, display an empty list with a message to the User. |

## Profile:
| UC 04.01 |  |
|---|---|
| Name | ProfileCreation |
| Participating Actors | User |
| Goal | User should have a unique profile assigned to them. |
| Trigger | On first start of app. |
| Precondition | None. |
| Postcondition | On success, a unique profile is made for the user. |
| Related Artifacts | US 03.01.01 |
| **Basic Flow** | |
| 1 | App prompts user for desired username. |
| 2 | User enters desired username. |
| 3 | App creates profile for new username. |
| **Exceptions** | |
| 3 | If entered username matches that of another User, notifies user and prompts for a different name. |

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
| Trigger | When editing a habit event, user selects add location option. |
| Precondition | The User must have GPS and location services activated on their phone as well as habit event they wish to update. |
| Postcondition | The habit event should now list the new location. |
| Extends | UC 02.01, UC 02.04 |
| Related Artifacts | US 06.01.01 |
| **Basic Flow** | |
| 1 | App prompts for location permission. |
| 2 | User grants permission. |
| 3 | App displays current location on habit event view. |
| **Exceptions** | |
| 2 | If User denies permission, do not make any attempt to add a location. |

| UC 06.02 |  |
|---|---|
| Name | ViewMapFilteredHistory |
| Participating Actors | User |
| Goal | User should be able to view a Map that displays the locations of their habit events from their filtered habit history. |
| Trigger | When viewing habit history, User selects view on map option. |
| Precondition | User should have filtered their habit history by some search criteria. |
| Postcondition | On success, a map displaying the locations of user's filtered habit events is displayed. |
| Related Artifacts | US 06.02.01 |
| **Basic Flow** | |
| 1 | App displays zoomed out map showing locations of filtered habit events. |
| **Exceptions** | |
| 1 | If there are no locations, display a map with no markers. |

| UC 06.03 |  |
|---|---|
| Name | ViewMapAllEvents |
| Participating Actors | User |
| Goal | User should be able to view the locations of all of their own habit events as well as those from users that they follow. |
| Trigger | On menu selection. |
| Precondition | User has events with locations or is following some users with habits that have locations. |
| Postcondition | On success, a map displaying the locations of all the events is shown. The locations of the followed events appear as a different color. |
| Related Artifacts | US 06.03.01 |
| **Basic Flow** | |
| 1 | App displays locations of all events. |
| **Exceptions** | |
| 1 | If events do not have any locations, do not make any changes to the map screen. |

| UC 06.04 |  |
|---|---|
| Name | HighlightNearbyHabitEvents |
| Participating Actors | User |
| Goal | User should be able to display a map showing all events from themselves and users they follow that are in a 5km radius of their current location. |
| Trigger | When viewing all events on map, User selects nearby events option. |
| Precondition | User should have GPS and location services turned on. User should be following some people with habits that have locations. User should have some habits that have locations. |
| Postcondition | On success, only events within 5km of last known location are shown on the map. |
| Extends | UC 06.03 |
| Related Artifacts | US 06.04.01 |
| **Basic Flow** | |
| 1 | App displays a map showing any events with 5km of last known location.|
| **Exceptions** | |
| 1 | If there are no habits in the radius, don't show any markers. |

## Offline Behaviour:
| UC 07.01 |  |
|---|---|
| Name | SyncOfflineChanges |
| Participating Actors | User |
| Goal | User should be able to add/edit/delete habits/events offline and sync them to the server once connection is established.  |
| Trigger | Connection to the server. |
| Precondition | A local file containing any offline changes. A server containing some version of the habits/events. |
| Postcondition | The information on the server is synced up to information in the local file. |
| Related Artifacts | US 07.01.01 |
| **Basic Flow** | |
| 1 | User makes some changes while offline. |
| 2 | App detects an internet connection and syncs changes. | 
| **Exceptions** | |
| 2 | If sync fails, notify User, wait for a period, and then try again. |