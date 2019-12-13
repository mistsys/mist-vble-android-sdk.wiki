### Background Mode
Mist SDK do have power optimized way of working in the background for the use case of analytics. You can specify Send-Time and Rest-Time for SDK to work in the background.

**Send-Time**: SDK will work for the mentioned minutes and then will rest for the specified minutes .      
**Rest-Time**: SDK will stop collecting data and sending it to cloud for the specified number of minutes.

You also have the option to set the Beacon scanning mode as well.

We can set state and parameters with something like below:

#### Background : 
```java
mstCentralManager.setAppMode(new AppModeParams(AppMode.BACKGROUND,BatteryUsage.LOW_BATTERY_USAGE_LOW_ACCURACY,mShouldWorkInBackground,mSendDuration,mRestDuration))
```

#### Foreground: 
```java
mstCentralManager.setAppMode(new AppModeParams(AppMode.FOREGROUND,BatteryUsage.HIGH_BATTERY_USAGE_HIGH_ACCURACY,mShouldWorkInBackground,mSendDuration,mRestDuration))
```

For more detail, you can see the implementation in the sample app [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp/mist-sample-background)