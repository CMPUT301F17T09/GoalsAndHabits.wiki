# To-Do for Project Part 4:
## User Stories:
### Should be complete by October 23rd:
* As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.
* As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.
* As a participant, I want to view a given habit and its details.
* As a participant, I want to delete a habit of mine.
* As a participant, I want to edit the details of a habit of mine.
### Should be complete by October 30th:
* As a participant, I want a habit to have a plan for what days of the week it should regularly occur.
* As a participant, I want to see what habits I need to do today
* As a participant, I want to add a habit event to my habit history when I have done a habit as planned.
* As a participant, I want a habit event to have an optional comment of no more than 20 characters.
* As a participant, I want to view a given habit event and all its available details.
### Should be complete by November 6th:
* As a participant, I want to edit the details of a habit event of mine.
* As a participant, I want to delete a habit event of mine.
* As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).
* As a participant, I want to be uniquely identifiable.
### Part 4 due November 13th
  Remaining time up until due-date should be used for testing and bugfixing

## Use Cases:
* ### Create New Habit
  + Participating Actors: User
  + Goal: User creates a new habit with a title, reason, and date to start.
  + Trigger: User taps 'create new habit' button
  + Precondition: User knows desired title, reason, and date.
  + Postcondition: On success, a new habit is created.
* ### View Habit Details
  + Participating Actors: User
  + Goal: User views a specified habit's title, reason, date to start, and any other values related to that habit.
  + Trigger: User taps a 'view/edit habit' button associated with the specified habit.
  + Precondition: User selects a specific habit to view
  + Postcondition: On success, the user is presented with a detailed detailed overview of the specified habit's values.jj
* ### Delete Habit
  + Participating Actors: User
  + Goal: User deletes a specified habit.
  + Trigger: User taps 'delete' button associated with the specified habit.
  + Precondition: User knows which habit they want to delete.
  + Postcondition: On success, the specified habit is deleted.
* ### Edit Habit
  + Participating Actors: User
  + Goal: User edits the title, reason, date, or other value of a specified habit.
  + Trigger: User taps 'view/edit habit' button associated with the specified habit, then taps an edit button associated with the specific value of the habit they wish to change.
  + Precondition: User selects a specific habit to edit
  + Postcondition: On success, the value the user selected is changed and saved.
* ### Create Habit Event
  + Participating Actors: User
  + Goal: A habit event is added to the user's habit history.
  + Trigger: User taps 'yes' on a confirmation dialogue asking if they'd like this habit to be added to their history.
  + Precondition: After a user completes a habit they have created, this option becomes available.
  + Postcondition: On success, a habit event is created and stored in the user's habit history containing the completed habit's title, reason, date completed, optional comment, and any other relevant values.
* ### Delete Habit Event
  + Participating Actors: User
  + Goal: A habit event is deleted from the user's habit history.
  + Trigger: User taps 'delete' button associated with a specific habit event.
  + Precondition: User knows the title or date of the habit event they wish to delete.
  + Postcondition: On success, the specified habit event is removed from the user's habit history.
* ### View Habit Event Details
  + Participating Actors: User
* ### Edit Habit Event Details
  + Participating Actors: User
* ### View list of habits
  + Participating Actors: User
* ### View habit history
  + Participating Actors: User
* ### Create unique identifier (profile)

# To-Do for Project Part 5:
## User Stories:
### Should be complete by November 20th:
* As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.
* As a participant, I want a habit event to have an optional photograph to record what happened.
* As a system administrator, I want the storage for each photographic image to be under 65536 bytes.
* As a participant, I want to filter my habit history list to show only a particular type of habit.
* As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.
* As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.
* As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.
### Should be completed by November 27th:
* As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.
* As a participant, I want to optionally attach my current location to a habit event.
* As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.
* As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.
* As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.
* As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.
### Any additional features and bugfixing should be finished by December 1st
  This allows for time to address any surprises that may occur before due date of December 4th.

## Use Cases:
* Check habit status
* Add photograph to habit event
* Filter habit history
* Request to follow
* Grant request to follow
* Add location to a habit event
* View map of habit events
* Highlight nearby habit events
* Offline add/edit/delete habits
* Synchronize offline changes

