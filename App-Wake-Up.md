### App Wake Up
App wakeup is like waking up the app from the killed state when its get in range of register beacon. This is more of app side feature and nothing to do with SDK. You can, however, start the SDK in the background when you receive the callback in killed state and use it for analytics purpose rather the navigation/location.

For wakeup, we are using the [Google Nearby API](https://developers.google.com/nearby/messages/android/get-started)

We have a sample for the wake up which can be found [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp/mist-sample-wakeup)