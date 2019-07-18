### Purpose
We want to find ways to optimize what goal information we display to users and how we do it. To that end, we identify the following goals of data visualization:
* show as much of the information that users care about as possible
* show as little of the information that users don't care about as possible
* Make the individual information easy and quick to understand
* Make comparing one's information/performance (i.e number of tasks completed) to others in the goal easy
The following are several visualization ideas we experimented with:

### Circle Graph
<img src="https://user-images.githubusercontent.com/38739818/56321860-6e5bcf80-611c-11e9-925f-7c4002eb5e53.png" width="150"/> 

Two similar ideas here. One, for n users, each user gets 1/n of the circle and the amount of that part of the circle that is filled up is proportional to the amount of the events so far (or total that exist in the goal) that the user has completed. The other is a pie chart in which each user gets a slice proportional to their net profit, net debt, or contributions to the pot.

Pros:
* Visually appealing
* Can capture a "slice of the pie" visualization for considering how the pot will be divided up

Cons:
* Scaling can be weird when making a goal with many users
* Unclear what information to represent (i.e number of events attended vs cash penalty vs net money from goal)
* Not very intuitive to users
* For pie chart, no way to display negative values if displaying profit or debt and users who haven't missed an event would have no slice if displaying contributions to the pot.

### Positive-Negative Bar
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/Plus-Minus-Bar.png" width="25%">

A centered bar for each user in which a user with 0 net debt will simply have a line in the middle of the screen, a user with net profit will have a green bar starting from the middle and extending to the right (positive direction) proportional to the magnitude of the profit, and a user with net debt will have a red bar starting from the middle and extending to the left (negative direction) proportional to the magnitude of the debt.

Pros:
* Cool and intuitive way to show everyone's current net financial standing in the group

Cons:
* Information displayed (net money from goal) is redundant with the number already displayed on the side of the graph
* Finding green and red colors (or other sensible colors) for both directions that is appealing to the eye is somewhat difficult.

### Triple Progress Bar
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/Triple-Progress-Bar.png" width="25%">

A progress bar with 3 colors: a white background across the entire bar representing all of the events in the goal, a full-colored section representing the proportion of events already completed by the user, and a semi-colored middle-section representing the highest progress possible for the user if they complete all the remaining goals.

Pros:
* Different than just a regular old progress bar
* Direct comparison for how many of the events people have done relative to each other
* Can see end potential for all users

Cons:
* Not intuitive for users
* The "potential" bar is somewhat redundant because people's potential bars will always be the same relative to each other as their current progress bars.

### Standard Progress Bar
<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_active.png" width="40%">

A standard progress bar displaying what proportion of the total events in the goal a user has completed. So if a goal has 10 events, and the user has completed 3 of the 5 events that have happened thus far, their bar will be 30% full.

Pros:
* Intuitive and simple
* Shows users info they want/need (how many goals have I done)
* Easy comparison to others

Cons:
* Perhaps a bit bland relative to some of the other ideas.

As of the end of June 2019, we are running with the Standard Progress Bar display, as user testing found that other visualizations struggled to intuitively convey to the user their relative progress and their debt; this was the only interface that made sense to everybody immediately.