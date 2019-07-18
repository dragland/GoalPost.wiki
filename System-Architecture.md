From the established [functional flow](https://github.com/dragland/GoalPost/wiki/Functional-Flow) & [design specifications](https://github.com/dragland/GoalPost/wiki/Design-Specifications), we designed the following architecture to handle the operations & [state management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management) necessary.

### System architecture diagram
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTcj8aRlEeXgu_qAhYIugT8xC0sdZYblWw6zErl9qYc8dgqkmSVwfKxPk_NY1r-k4mFiK5VpO8QI8GT/pub?w=1542&amp;h=751">

Each grey box represents a [screen](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens) for the user, and each blue box represents an [action or operation](https://github.com/dragland/GoalPost/wiki/Functional-Flow) that is necessary to function. To learn more about the individual parts of this diagram, please check out [Navigation & Screens](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens) and [State & Data Management](https://github.com/dragland/GoalPost/wiki/State-&-Data-Management).

### Technology stack
Frontend
* For our overall framework, we decided to go with [React Native](https://facebook.github.io/react-native/) since it uses modern web technologies and allows us to in theory build for both IOS and Android using the same front end code.
* We also decided to focus on [Android Studio](https://developer.android.com/studio) for our development, as it was easier for us to rapidly develop and test, as we all had access to an android phone.

Backend
* For our backed database & persistent state management, we decided to go with Google's [Firebase API](https://firebase.google.com/) as it was designed for our sort of application (fast retrieval of many small documents), and had a strong community and was compatible with React Native.
* For our authentication, we decided to outsource with the [Facebook API](https://developers.facebook.com/), as almost everybody has a Facebook account, we wouldn't have to reinvent the wheel of login security, and Facebook has the ability to get data about friends, meaning that we could allow existing users to invite new users to our app, fostering growth and engagement.