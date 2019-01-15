### Background Mode
Mist SDK do have power optimised way of working in the background for the use case of analytics. You can specify Send-Time and Rest-Time for SDK to work in the background.

Send-Time: SDK will work for the mentioned minutes and then will rest for the specified minutes.
Rest-Time: SDK will stop collecting data and sending it to cloud for the specified number of minutes.

You also have the option to set the Beacon scanning mode as well.

We can set state and paraters with something like below:

Background : 
```
mstCentralManager.setAppMode(new AppModeParams(AppMode.BACKGROUND,BatteryUsage.LOW_BATTERY_USAGE_LOW_ACCURACY,mShouldWorkInBackground,mSendDuration,mRestDuration))
```

Foreground: 
```
mstCentralManager.setAppMode(new AppModeParams(AppMode.FOREGROUND,BatteryUsage.HIGH_BATTERY_USAGE_HIGH_ACCURACY,mShouldWorkInBackground,mSendDuration,mRestDuration))
```

For more detail, you can see the implementation in the sample app [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp/mist-sample-background)

### App Wake Up
App wakeup is like waking up the app from the killed state when its get in range of register beacon. This is more of app side feature and nothing to do with SDK. You can, however, start the SDK in the background when you receive the callback in killed state and use it for analytics purpose rather the navigation/location.

For wakeup, we are using the [Google Nearby API](https://developers.google.com/nearby/messages/android/get-started)

We have a sample for the wake up which can be found [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp/mist-sample-wakeup)