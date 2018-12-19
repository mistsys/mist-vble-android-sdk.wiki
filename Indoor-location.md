To get location information from Mist SDK implement **MSTCentralManagerIndoorOnlyListener** callbacks in your application.

#### Getting Location Info
Location response is used to know the position of the user in that particular floorplan. To get the coordinates of the user’s location please use following callback:

```
onRelativeLocationUpdated(MSTPoint relativeLocation, MSTMap[] maps, Date dateUpdated)
```

This callback returns updated location of the mobile client (as a point (X, Y)) measured in meters from the map origin. You can get the map detail of your current map from maps[0].

* **MSTPoint** x: relative x,
* **MSTPoint** y: relative y,
* **hasMotion**: is the user in motion ,
* **mstPointType**: type Cloud, 
* **Last known latency**: latency in the network,
* **heading**: compass heading,
* **headingFlag**: availability of compass heading

For more detail, you can see the implementation in the sample app [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp/mist-sample-indoor-location)