The following architecture is designed to facilitate the complex state and data management of the user and goal objects behind the scenes, handling synchronous state operations and providing a clean abstraction layer for use within the rest of the application.

### System architecture diagram

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTcj8aRlEeXgu_qAhYIugT8xC0sdZYblWw6zErl9qYc8dgqkmSVwfKxPk_NY1r-k4mFiK5VpO8QI8GT/pub?w=1542&amp;h=751">

Each grey box represents a [screen](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens) for the user, and each blue box represents an [action or operation](https://github.com/dragland/GoalPost/wiki/Functional-Flow) that is necessary to function. Green represent state management on the actual phone, red represents [reads](https://github.com/dragland/GoalPost/wiki/API-Reference) from backend, and yellow represents [writes](https://github.com/dragland/GoalPost/wiki/API-Reference) to backend. Through this architecture, we gain a multitude of benefits such as:
* Modularizing the necessary operations into a clean [API](https://github.com/dragland/GoalPost/wiki/API-Reference).
* Ensuring that the operations are atomic and works hand in hand with the [navigational flow](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens).
* Ensuring that the state is synchronized under the hood between the operations and the application.
* Avoid edge cases like creating or logging in a user without rest of application having to worry about it.
* Syncing the user and goal databases automatically during each operation, so that the front end doesn't have to worry about race conditions.

### Database design

##### User:
```
db.users[userID] : {
	user_name : "",
	profile_pic : "",
	pending_goals : [],
	active_goals : [],
	completed_goals : []
};
```

The user object is populated from the authentication flow, and maintains its own tracked state of its goals.

It is important to note that a goal has no concept of if it is pending, active, or complete, this API automatically syncs each user's state by moving the `goalID` into the corresponding list.

##### Goal:
```
db.goals[goalID] : {
	goal_name : "",
	event_times : [date],
	user_logs : {user : [checkin]},
	penalty : 0
};

```

The goal object is constructed through the application, and contains a list of users, combined pending & active.

The event times are stored as an array of `Date()` objectes inside `event_times`, with each time being the chosen time that an "event" starts, and will be when the user is sent a push notification. 

The history of users and their checkins are stored inside the `user_logs` map, where each user has an array corresponding to `event_times` that stores if they completed a specic event or not.

Check out [event management](https://github.com/dragland/GoalPost/wiki/Event-Management) for more.