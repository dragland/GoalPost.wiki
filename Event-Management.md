Once inside an active goal, there are a couple important parts that have to be considered when managing the events that comprise the goal. For example, checking in can only be done during a window and cannot be done for future events, notifications have to be configured for all users, and the active goal screen must be able to display the summary and scoreboard in a visually appealing way once if gets its data from the backend [API](https://github.com/dragland/GoalPost/wiki/API-Reference).

### Understanding the goal & event state
* Query goal information for `userid` & `goalid` using [API](https://github.com/dragland/GoalPost/wiki/API-Reference)
* Extract timestamps for notifications from `goal.event_times`
* Extract user checkin history from `goal.user_logs[userID]`
The checking logs for the state of each user with regards to the goal's events are stored within the compound structure `user_logs`, which maps a userID to an array of states (`-1` for blank, `0` for failed, and `1` for success) for each event that is correspondingly indexed to event_times.

For example, the following would indicate that the user already checked into the first event as present: `goal.user_logs[userID][0] = 1;`

Useful derivations for displaying this information include:
* User's completed events = `num of entries == 1;`
* User's score = `(num of entries == 1) * penalty;`
* User's progress = `(num of entries == 1) / (length of event_times);`
* Money that a user owes = `((length of event_times) - (num of entries == 1)) * penalty;`

### Notifications
These can only be scheduled once per goal for each user, so they are set when the user creates a goal or accepts a pending goal. The user can open the app through the notification but check-in state can only be changed from the active goal screen.

### Checking in
The ability to check into an event expires at midnight of the day of that event, and the goal ends on the last event day.
* Use `Date()` to get "now".
* An event is valid until midnight, so find event with `day == now's date`.
* Check if log is `1`, if so disable checkin button.
* Else, enable button and if pressed, call [API](https://github.com/dragland/GoalPost/wiki/API-Reference) to checkin, and disable button.

### API Usage
```js
import { GoalManager } from '../services/goalManagement';
```

##### Calculating the event index:
```js
var { eventIndex, disable } = GoalManager.getEventIndex(this.state.userID, goal.event_times, goal.user_logs);
```

This is called from the active goal flow in order to determine which event we are currently in, if any.

##### Calculating the user score map in sorted order:
```js
const logs = GoalManager.getSortedUsers(goal.user_logs, goal.event_times, goal.penalty)
```

This is called both during an active goal, and from a completed goal, in order to get a list of user objects sorted by relative progress, where each user object contains their `userID`, `progress` percentage, and $`debt`.

##### Calculating the total pot:
```js
const pot = GoalManager.getTotalPot(goal.user_logs, goal.event_times, goal.penalty);
```

This is called both during an active goal, and from a completed goal, in order to parse the `goal.user_logs` into a single number representing the total sum of debts.