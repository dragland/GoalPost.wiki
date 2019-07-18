This project uses [React Native](https://facebook.github.io/react-native/docs/getting-started) to build for Android, and uses [Firebase](https://firebase.google.com/) for the backend database.
This document lists all of the prerequisite parts that you need to have installed before you can build.

### Setting up the development environment
* [Install Node.js](https://nodejs.org/en/download/)
* [Install React Native](https://facebook.github.io/react-native/docs/getting-started.html)
* [Install Android Studio](https://facebook.github.io/react-native/docs/getting-started.html)

### Getting the source code
* `git clone git@github.com:dragland/GoalPost.git`

* `cd GoalPost/GoalPost`
* `npm install`
* `rm -rf node_modules/react-native-push-notification/.git`
  * Yes I know this looks jank, it's an issue with this dependency, they pushed a `.git` subfolder and that breaks the npm install script, and this is their suggested fix.
* `npm install`

### Setting up the backend database
* [Create a Firebase project](https://firebase.google.com/docs/android/setup)
* Register your app with Firebase
![](https://github.com/dragland/GoalPost/blob/master/wiki/firebase_project.png)
* Get Firebase configuration file (`google-services.json`)
![](https://github.com/dragland/GoalPost/blob/master/wiki/firebase_json.png)
* Move `google-services.json` into `GoalPost/android/app`

### Using the Facebook API
* [Register app with Facebook](https://developers.facebook.com/)
* Install react-native Facebook SDK:
  - `react-native install react-native-fbsdk`
  - `react-native link react-native-fbsdk`
* Configure Native Project for Facebook with Android
  - [React Native v0.30 or higher](https://developers.facebook.com/docs/react-native/configure-android-current)
  - [React Native v0.29 or lower](https://developers.facebook.com/docs/react-native/configure-android-legacy)
* [Add Facebook App Id to strings.xml and declare com.facebook.sdk.ApplicationId in AndroidManifest.xml](https://developers.facebook.com/quickstarts/?platform=android) 
* [Enable Login through Facebook](https://developers.facebook.com/docs/react-native/login)
* Generate and save Facebook developer key hashes:
  - keytool -exportcert -alias androiddebugkey -keystore "C:\Users\USERNAME\.android\debug.keystore" | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" sha1 -binary | "PATH_TO_OPENSSL_LIBRARY\bin\openssl" base64
* After releasing, generate and save Facebook release key hash:
  - keytool -exportcert -alias YOUR_RELEASE_KEY_ALIAS -keystore YOUR_RELEASE_KEY_PATH | openssl sha1 -binary | openssl base64
* [Register hashes with Facebook](https://developers.facebook.com/)
* **Note:** Information on users' Facebook friends who have not already logged on to the app is [unattainable since graph API v2.0](https://developers.facebook.com/docs/apps/faq). Friends can still be invited to the app via the [message](https://developers.facebook.com/docs/sharing/android#message) or [sharing](https://developers.facebook.com/docs/sharing/android#linkshare) dialogs. 

### Running on device
* Enable Debugging over USB on Android phone
* `react-native run-android`
* [Troubleshooting](https://facebook.github.io/react-native/docs/running-on-device)
* [Deploying](https://facebook.github.io/react-native/docs/signed-apk-android)

### Deployment to Google Play store
* [Generate signed keys](https://facebook.github.io/react-native/docs/signed-apk-android)
* Update version number in `GoalPost/android/app/build.gradle`
  * [more info here](https://stackoverflow.com/questions/35924721/how-to-update-version-number-of-react-native-app)
* [This fixes a strange build error don't question it](https://github.com/facebook/react-native/issues/22234#issuecomment-437812451)
* `cd GoalPost/android`
* `./gradlew bundleRelease`
* `./gradlew assembleRelease`
* `cd ..`
* `react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res/`
* `react-native run-android --variant=release`
* Built APK file should now be in `GoalPost/android/app/build/outputs/apk/release/app-release.apk`
* [Upload to google Play console](https://play.google.com/apps/publish/)

### Overview of key files
* App initialization
  * `GoalPost/index.js`
  * `GoalPost/App.js`
  * `GoalPost/routes.js`
* App screens 
  * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens)
  * `GoalPost/src/screens/login.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#login-flow)
  * `GoalPost/src/screens/home.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#home-goals-list-flow)
  * `GoalPost/src/screens/createGoal.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#create-a-goal-flow)
  * `GoalPost/src/screens/pendingGoal.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#pending-goal-flow)
  * `GoalPost/src/screens/activeGoal.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#active-goal-flow)
  * `GoalPost/src/screens/completeGoal.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#completed-goal-flow)
* App services
  * `GoalPost/src/services/database.js` 
    * [more info here](https://github.com/dragland/GoalPost/wiki/API-Reference)
  * `GoalPost/src/services/goalManagement.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Event-Management)
  * `GoalPost/src/services/notifications.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Navigation-&-Screens#notification-flow)
  * `GoalPost/src/services/FacebookService.js`
    * [more info here](https://github.com/dragland/GoalPost/wiki/Authentication)

### Main challenges
* React Native & Android Studio is a pain to setup for the first time
* node_modules/react-native-push-notification breaks the install script unless you delete the .git folder
* Firebase operations return promises, not hanging code, meaning that any parent caller that uses data from the database or a derivation of that data needs to resolve the promise before it does anything with the data
* Facebook API has deprecated components making it hard to grab user info for those that haven't logged in already
* Making the logic for payouts at the end of the goal was actually non-trivially difficult as a graph of payments in different directions: settled on making everyone in negative pay the winner and then winner pays the other users who are in positive
* Constant changes from user testing took up more time than we had initially thought
* Calls to database would take time, causing issues in intermediate screen states (i.e homescreen after log-in said "Hi None!" for a second before getting the actual username)
* Setting default states was important and non-intuitive: for the active goals screen, we default the check-in buttons to be disabled but immediately disable if the user has already checked-in. We eventually realized that this left a brief moment where the buttons were enabled, making for potential abuse of the check-in system
* When already logged in, the app opens the log-in screen for a second before loading up the homescreen
* Push notifications had a few issues: we can't get the push notification to close upon being clicked or open up the goal the notification is for, only open the app. For checking-in through the notification, it would work if the user clicked on the notification when the app was already open, but not if the app was closed. This would be very confusing for users so we deprecated this feature.