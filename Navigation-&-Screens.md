The navigation and individual screens were designed with [state management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management) in mind, and center around a clean hub that lists all the goals in their states, and when a user selects a goal, it will take them to a screen that is a function of the goal and state of the goal. This allows us to cleanly define a [state machine](https://github.com/dragland/GoalPost/wiki/Functional-Flow) for each goal and avoid edge cases and illegal operations by connecting navigation to the atomic under the hood syncing of states between users and goals.

### Navigation
The user starts by logging into the app, and then being taken to the home goal hub screen. From here they can create a new goal, manage active goals, deal with pending goals, or view a completed goal. Each of these operations takes them to a new screen that only deals with that one goal, and when the operation completes, the user is sent back to the home hub so that they can interact with their other goals.
* state management between operations and application
* API for handling data object creation and retrieval
* under the hood atomic flow design

### Login flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_login.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_facebook.png" width="40%">
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_login.png" width="40%">
* Cases for creating a new user or logging in an existing user and synchronizing their goal lists is handled by the [State-&-Data-Management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management).

### Home goals list flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_home.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_home.png" width="40%">
* Under the hood syncing of users and goals is handled on a user by user basis when they login by the [State-&-Data-Management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management).

### Active goal flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_active.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_active.png" width="40%">
* The mechanics of checking in are handled by the [Event management](https://github.com/dragland/GoalPost/wiki/Event-Management) and [Visualization](https://github.com/dragland/GoalPost/wiki/Visualization).

### Create a goal flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_create.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_create.png" width="40%">
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_create_friends.png" width="40%">
* Cases for activating and inviting friends are handled by the [State-&-Data-Management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management).

### Pending goal flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_pending.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_pending.png" width="40%">
* Under the hood syncing of users and goals is handled on a user by user basis when they login by the [State-&-Data-Management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management).

### Completed goal flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_complete.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_complete.png" width="40%">
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_complete_cashout.png" width="40%">
* The cashing out logic is handled by the [Payment Algorithm](https://github.com/dragland/GoalPost/wiki/Payment).

### Notification Flow
![](https://github.com/dragland/GoalPost/blob/master/wiki/architecture_notification.png)
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_notify.png" width="40%">
* The mechanics of notifying the user are handled by the [Event management](https://github.com/dragland/GoalPost/wiki/Event-Management).