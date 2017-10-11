# To-Do for Project Part 4:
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
  + Trigger: User taps a 'view habit' button associated with the specified habit.
  + Precondition: User selects a specific habit to view
  + Postcondition: On success, the user is presented with a detailed detailed overview of the specified habit's values.jj
* ### Delete Habit
  + Participating Actors: User
  + Goal: User deletes a specified habit.
  + Trigger: User taps 'delete' button associated with the specified habit.
  + Precondition: User knows which habit they want to delete.
  + Postcondition: On success, the specified habit is deleted.
* ### Edit Habit
* ### Create Habit Event
* ### Delete Habit Event
* ### View Habit Event Details
* ### Edit Habit Event Details
* ### View list of habits
* ### View habit history

## User Stories:
* As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.
* As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.
* As a participant, I want to view a given habit and its details.
* As a participant, I want to delete a habit of mine.
* As a participant, I want to edit the details of a habit of mine.
* As a participant, I want a habit to have a plan for what days of the week it should regularly occur.
* As a participant, I want to see what habits I need to do today
* As a participant, I want to add a habit event to my habit history when I have done a habit as planned.
* As a participant, I want a habit event to have an optional comment of no more than 20 characters.
* As a participant, I want to view a given habit event and all its available details.
* As a participant, I want to edit the details of a habit event of mine.
* As a participant, I want to delete a habit event of mine.
* As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).

# To-Do for Project Part 5:
## Use Cases:


## User Stories:
* As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.
* As a participant, I want a habit event to have an optional photograph to record what happened.
* As a system administrator, I want the storage for each photographic image to be under 65536 bytes.
* As a participant, I want to be uniquely identifiable.
* As a participant, I want to filter my habit history list to show only a particular type of habit.
* As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.
* As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.
* As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.
* As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.
* As a participant, I want to optionally attach my current location to a habit event.
* As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.
* As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.
* As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.
* As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.