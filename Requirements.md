## Habits:
| UC 01.01.01 |    |
|------|---------|
| Name | CreateNewHabit |
| Participating Actors | User |
| Goal | User creates a new habit with title, reason, and date to start. |
| Trigger | User taps 'create new habit' button |
| Precondition | User knows desired title, reason, and date. |
| Postcondition | On success, a new habit is created |

| UC 01.02.01 |   |
|---|---|
| Name | ViewHabitDetails |
| Participating Actors | User |
| Goal | User views a specified habit's title, reason, date to start, and any other values related to that habit. |
| Trigger | User taps a 'view/edit habit' button associated with the specified habit. |
| Precondition | A habit has been created and selected by the User.|
| Postcondition | On success, the user is presented with a detailed detailed overview of the specified habit's values. |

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
| Postcondition | On success, all habits for the day are displayed in a scrollable list.|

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
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 02.04.01 |  |
|---|---|
| Name | EditHabitEvent |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 02.05.01 |  |
|---|---|
| Name | AddPhotoHabitEvent |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

## Habit History:
| UC 03.01.01 |  |
|---|---|
| Name | ViewHabitHistory |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 03.02.01 |  |
|---|---|
| Name | FilterHabitHistory |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

## Profile:
| UC 04.01.01 |  |
|---|---|
| Name | ProfileSignup |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 04.02.01 |  |
|---|---|
| Name | ProfileLogin |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

## Habit Following and Sharing:
| UC 05.01.01 |  |
|---|---|
| Name | RequestFollow |
| Participating Actors | User A, User B |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 05.02.01 |  |
|---|---|
| Name | GrantFollowRequest |
| Participating Actors | User A, User B |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 05.03.01 |  |
|---|---|
| Name | ViewFollowers |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 05.04.01 |  |
|---|---|
| Name | ViewFollowing |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

## Geolocation and Maps:
| UC 06.01.01 |  |
|---|---|
| Name | ViewMapHabitEvents |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 06.02.01 |  |
|---|---|
| Name | HighlightNearbyHabitEvents |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

| UC 06.03.01 |  |
|---|---|
| Name | AddLocationHabitEvent |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |

## Offline Behaviour
| UC 07.01.01 |  |
|---|---|
| Name | SynchOfflineChanges |
| Participating Actors | User |
| Goal |  |
| Trigger |  |
| Precondition |  |
| Postcondition |  |