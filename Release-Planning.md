#  Future Implementations (Outstanding Issues After Project Part 5):
* Likes and comments are displayed when added, but are not saved to the habit event.
* Editing a habit event will make its comment non-null, allowing it to be found when filtering by comment.
* Comment/Habit Type search uses regex and crashes upon searches using special characters
* Some TextViews (Habit Status, Habit Schedule) Can become too long and go beyond the emulator/phone screen edge
* Date picker dialogs are not restricted to the past and present, and users can add habit events for the future
* Profile can become null and may result in app crashing
* Days in between counts incorrectly. Returns 1 for days in between two dates on the same day, should return 0.

# Project Part 4:
| Week 1 | Assigned To: | Week 2 | Assigned To: | Week 3 | Assigned To: |
|-------------------|--------------|------------------|--------------|------------------|--------------|
| Create Habit | Andrew | Edit Habit | Simone | View Habit History (Sorted) | Ken  |
| Create Habit Event | Andrew | Edit Habit Event | Simone (pushed to Part 5) | Delete Habit | Simone |
| View Habit Details | Ken | Habit Schedule & Comment | Tony | Delete Habit Event | Simone (Pushed to Part 5) |
| View Habit Event Details | Ken | View Habit List | Ken | Add Photo to Habit Event | Simone (pushed to Part 5) |
| Profile Setup | Celeste | Add Habit to History | Tony |  |  |

# Project Part 5:
* Note: "Pushed" here means "completion deadline pushed" 

| Week 1 | Assigned To: | Week 2 | Assigned To: | Week 3 | Assigned To: |
|-------------------|--------------|-------------------|--------------|------------------|--------------|
| Habit Status Indicator | Andrew (continued work in all weeks) | View Followers | Celeste (pushed to week 3) | Map Following Habit Events | Ken |
| Filter Habit History by Type | Celeste (pushed to week 2) | View Following | Celeste (pushed to week 3) | Highlight Nearby Habit Events | Ken |
| Filter Habit History by Comment | Celeste (pushed to week 2) | Add Location to Habit Event | Ken (pushed to week 3) | Sync Offline Changes | Andrew (pushed back to week 2) |
| Request to Follow | Celeste (pushed to week 2) | View Habit Events on Map | Ken (pushed to week 3) | Wow Factor | Celeste |
| Grant Follow Request | Celeste (pushed to week 2) | Habit Schedule | Andrew | Demo Video | Tony |
| Implement ElasticSearch Server | Andrew | Habit Stats | Andrew |  |  |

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
* As a participant, I want to be uniquely identifiable.
* As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.
* As a participant, I want a habit event to have an optional photograph to record what happened.
* As a system administrator, I want the storage for each photographic image to be under 65536 bytes.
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

