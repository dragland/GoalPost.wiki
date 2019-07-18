In order to have a clean, modular interface, we transformed almost all of the [state & data management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management) into a simple API that synchronizes everything that it needs to on the Firebase backend without the frontend having to worry at all.
* `Cloud.loginUser(userID, userName, userPic)`
* `Cloud.loadUser(userID)`
* `Cloud.loadUsersMap(userID)`
* `Cloud.loadGoal(userID, goalID)`
* `Cloud.addGoal(userID, goalName, friends, eventTimes, penalty)`
* `await Cloud.checkInToEvent(userID, goalID, eventIndex, present)`
* `Cloud.acceptPendingGoal(userID, goalID)`
* `Cloud.rejectPendingGoal(userID, goalID)`
* `GoalManager.getEventTimes(startDate, endDate, weekdays, time)`
* `NotificationManager.scheduleNotifications(userId, userName, goalID)`

It is important to note that JavaScript uses [promices](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) rather than traditional synchronous return values, meaning that anytime you want to wait for the API to actually finish its operation on the backend, you should use `await` or `.then()`.

### API Usage
```js
import { Cloud } from "../services/database";
import { GoalManager } from "../services/goalManagement";
import { NotificationManager } from "../services/notifications";
```

##### Logging into the backend:
```js
await Cloud.loginUser(userID, userName, userPic);
```

This is called at the end of the authentication flow, once the unique profile ID, user name, and picture are extracted. Both new users and returning users call this function, the user database creation / updating is handled already.

##### Loading the user:
```js
let user = await Cloud.loadUser(userID);
```

This is called every time the home screen is opened, and syncs the user's state of its goals before returning them to the user.

##### Getting a map of all user Ids to their basic profile (user name & user picture):
```js
await users = Cloud.loadUsersMap(userID);
```

This function is used whenever a displaying a `user_name` is required as opposed to just using the `userID`, but updating all the user goal states is unnecessary.

##### Loading the goal: 
```js
let goal = await Cloud.loadGoal(userID, goalID);
```

This is called on any goal specific page, and asynchronously returns the object from the database 

##### Creating a new goal:
```js
let goalID = await Cloud.addGoal(userID, goalName, friends, eventTimes, penalty);
```

This is called once the create goal screen validates is inputs and ensures that all fields are filled and that the event is starting strictly in the future.

It is also called with a list of friend userIDs from the authentication service, a list of `Date()` objects for each event, and a numerical penalty.

##### Checking into a goal:
```js
await Cloud.checkInToEvent(userID, goalID, eventIndex, present);
```

This is called from the active goal screen & from a push notification. 

This option is only available for the window of an event, which is the entire day of its scheduled entry in `goal.event_times`.

Once pressed, with a boolean flag for being present, the backend will update the corresponding entry in the `goal.user_logs[userID][eventIndex]`.

Useful derivation for enabling checkin button:
* eventIndex = i in `goal.event_times` where `date(event_times[i]) == date(today)`
* buttonDisabled if `goal.user_logs[userID][eventIndex] == 0 || 1`

##### Accepting or rejecting a goal invite:
```js
await Cloud.acceptPendingGoal(userID, goalID);
```
```js
await Cloud.rejectPendingGoal(userID, goalID);
```

These functions are called in order to updated the goal and user objects to reflect which goals they are a part of.

##### Getting Event times of a goal
```js
GoalManager.getEventTimes(startDate, endDate, weekdays, time)
```
This is called upon creation of a goal to get the times of the notification reminders for each event in the goal. startDate and endDate are javascript Date objects, weekdays is a list of ints from 0 to 6, corresponding to Sunday through Saturday, consistent with the representation in javascript Date objects, and time is a Time object of the time of day for the notification. The return is a list of Date objects of the notification times.

##### Scheduling notifications of a goal
```js
NotificationManager.scheduleNotifications(userId, userName, goalID)
```

This is called when a user creates a goal or accepts a pending goal. The function extracts all notification times from FireBase using the goalID and schedules local notifications on the device for each of the events.