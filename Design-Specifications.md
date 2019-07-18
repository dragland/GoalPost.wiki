From our [need finding](https://github.com/dragland/GoalPost/wiki/Need-Finding) and [functional flow](https://github.com/dragland/GoalPost/wiki/Functional-Flow) development, we have identified the following feature set that we need, to create this product, along with their design specifications.

### Logging in with user profiles
* Outsourced through facebook api to handle authentication, profile management, and security.
* Eases buy in for members by piggybacking off of existing social network most people already use.
```diff 
+ User enters financial information in order to finish setup. (stretch feature)
```
* See [authentication](https://github.com/dragland/GoalPost/wiki/Authentication) for implementation details.

### Pending goals
* Need to handle race conditions and keep track of pending invites for users that are invited to join app.
* See [state management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management) for implementation details.

### Goal creation
* Object managed by us in backend.
* Contains user ids that goal applies to.
* Contains pending invites.
* Contains time data for goal.
* Contains time data for individual activities.
* Contains the score cost for missing activity can be chosen from drop down menu.
* See [data management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management) for implementation details.

### Goal and activity progress
* Push notifications to users before and after event to remind and check attendance.
* Tracks historical user contributions and total pot.
* Goal completion and winnings distribution.
 ```diff 
+ Anyone who misses activity gets automatically charged. (stretch feature)
```
```diff 
+ Winner cashes out slush pot of money. (stretch feature)
```
```diff 
+ Users must upload proof to show attendance. (stretch feature)
```
* See [event management](https://github.com/dragland/GoalPost/wiki/Event-Management) for implementation details.

### Screens
* Login screen
* Home goal hub screen
* Active goal screen
* Pending goal screen
* Create a goal screen
* completed goal screen
* See [navigation and screens](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens) for implementation details.