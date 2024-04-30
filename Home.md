<h1> Welcome to the Mist Android Location SDK Integration Guide! </h1>

## Table of Contents:     
1. [Introduction]()   
2. [System requirements](#system-requirements)   
3. [Installation](#installation)
    - [Installation using Maven Central](#installation-using-maven-central)  
    - [Installation - Manually using the framework](#installation-using-maven-central)
4. [Concepts](#concepts)
    1. [App Permissions](#app-permissions)
    1. [Mobile SDK Token]()
    1. [Floor Plan](#floor-plan---mistmap)
    1. [Position Access Points]()
    1. [WayFinding Paths]()
    1. [Virtual Beacon](#virtual-beacons)
    1. [Zones](#zones)
    1. [App Wakeup](#app-wakeup)                 
5. [Integration steps](#integration-steps)    
6. [Methods Available in IndoorLocationManager](#methods-available-in-indoorlocationmanager)
7. [FAQs](https://github.com/mistsys/mist-vble-ios-sdk/wiki/FAQs)    
      
   

# Introduction

The indoor location service and outdoor location service differ significantly. This is because most outdoor location services rely on GPS and other Global Navigation Satellite Systems (GNSS), which are obstructed by buildings' roofs and walls in the case of indoor location services. Consequently, GPS is not a suitable solution for our case study in terms of accuracy.
To attain indoor location services, we utilize MistSDK, which employs BLE technology for indoor positioning, wayfinding systems, proximity notification, and other features.

<u><b>MistSDKDR - Mist Software Development Kit Dead Reckoning.</u></b>
> By leveraging Mist's 16 vBLE antenna array access point, Mist SDK facilitates an indoor blue dot experience. With this SDK, you will have the ability to determine the user's location and deliver proximity-based notifications utilizing Mist's patented vBeacon technology.<br><br>__Why the word "dead reckoning"?__ <br>
MistSDK employs a dead reckoning technique to compute the user's current location. It does so by extrapolating their previous location based on known and estimated speeds over elapsed time. This implies that DR is devised to make use of all available location data that a user had when connected and continues to function as though the client is connected, even when facing disconnections or interruptions in the connection.

<br>
<u>Important features offered by our Mist SDK: </u>


- Indoor Location
    - Providing the coordinates in the map for your app to draw the blue dot location of the device.
- Virtual Beacon Notification
    - A beacon, which is not physically present, but a virtual one. A virtual beacon that is added on the web portal and known by your app through the SDK. It provides notifications when the device is near the location of the virtual beacon. 
- Virtual Zone Notification
    - Zones are defined on the Mist portal as areas within a map. The SDK provides notifications on going into a zone. 
- Wayfinding Path Information
    - Wayfinding paths are defined on the Mist portal. The SDK provides the coordinate information from the current blue dot to the nearest point in the paths, through the shortest path to a given coordinate in the same map. This information can be used by the app to draw the shortest route a user can take to a destination.


## System requirements  

1. Hardware Requirements:
    <ol type="a">
    <li> <a href=https://www.juniper.net/us/en/products/access-points.html?filters=ble-antenna:vble-array>Mist Access Point with vBLE support (AP)</a> - very important</li>
    - Mist uses an AP with 16 vBLE antennas to get the position of the device on the floor.
    <li><b>Android Mobile Device</b>: Since the Android emulator doesn’t have Bluetooth support, it will not work properly. We need a physical device with BLE support for application testing and development with the SDK.</li>
    </ol>
 
2. Software Requirements:
    <ol type="a">
    <li> Android Studio: 4.0 or later. </li>
    <li> Minimum Android SDK: API 26. </li>
    <li> Target Android SDK: API 29. </li>
    <li> Access to the <a href="https://manage.mist.com/signin.html#!signIn">Mist Account </a>
    <li> Mobile SDK secret</li>
    </ol>


# Installation 
## Installation using Maven Central        
To get started with Maven Central, go to settings.gradle and in plugin management, update
  
```groovy
pluginManagement { 
   repositories { 
      --- 
     mavenCentral()
   } 
} 
```
And add the following to your app module build.gradle, this will take care of both the Mist Core SDK and the DR SDK.

```groovy
implementation 'com.mist:core-sdk:4.0.0'
```
Add `import com.mist.android.*;` to get started.


## Installation - Manually using the framework
While manually setting up the SDK, you should include both the "Mist Core SDK" and the "DR SDK" in your application project.
* Download 'mist-framework.aar' and 'mist-mobile.aar' from [SDK Releases](https://github.com/mistsys/mist-vble-android-sdk/tree/master/Framework)
* Add the following to app/build.gradle in dependencies:

   ```groovy
   implementation files('libs/core-sdk.aar')
   api fileTree(include: ['*.jar'], dir: 'libs')
   ```
* In project/build.gradle, add the following in repositories: 

   ```groovy
   flatDir { dirs 'libs'}
   ```
* Add `import com.mist.android.*;` to get started.
          
# Concepts 
#### Things needed to make the SDK ready to work.
There are some mandatory steps to be taken initially to get started with an SDK:
1. App Permissions    
2. Mobile SDK token
3. Floor Plan (MistMap)
4. Position Access Points (APs) in the floor plan

And the following are necessary on a need-based basis:
1. Way-finding Paths
2. Virtual Beacons
3. Zones
4. App Wakeup

## App Permissions

The Mist SDK will require Bluetooth and location services to function on your device. Declare the following permissions in your application manifest file: For example

   ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
    <uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
   ```
**ACCESS_BACKGROUND_LOCATION** and **FOREGROUND_SERVICE** permissions are required when running the SDK in the background.

Now we are done with adding permissions. The next step is to create a Mobile SDK token to enroll the device in the Mist Cloud.

## Mobile SDK Token

The Mobile SDK token is a secret key which can be created from the [Mist portal](https://manage.mist.com/signin.html#!signIn). This key authenticates an SDK instance and identifies that it belongs to a specific organization in the Mist cloud.

<u>Why is this Mobile SDK token needed?</u>: <br>
   Mist provides the solution for indoor location services. With the Mobile SDK token we ensure that SDK instances are only used for specific organizations in the Mist cloud.
    <br>
    <u> Token Creation Steps:</u>
- To create a Mobile SDK token, you should have registered with the [Mist portal](https://manage.mist.com/signin.html#!signIn) 
- Go to Organization --> Mobile SDK as        

<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232499-aaa34657-c2e0-4a86-ba3c-75faa2b15c40.png">

- Create a new invitation. It will ask for the organization name, and once you give the name and hit save, you will get your token. Refer to the image for a better understanding.
        
<img width="646" alt="Screenshot 2023-04-15 at 8 26 15 PM" src="https://user-images.githubusercontent.com/122332297/232232538-4dcb2445-b54c-47ec-b8b1-8f2bbaddf16a.png">



## Floor Plan - (MistMap)

- Our goal is to provide indoor location services. This requires a map, specifically a floor plan.
- In the Mist portal, we can upload the floor plans. We call these the MistMaps.

<u>Maps Supported</u>
- Mist Map: Map type (jpeg, png, gif)
- Micello
- Jibestream

Conversion from Mist Coordinates to Other Maps __Jibestream__:<br>
jibestreamX = (mistX*1000)/mmpp
jibestreamY = (mistY*1000)/mmpp

where mmpp is millimetres per pixel, which is specific to the map and will be provided by Jibestream itself

<u>How to add the floor plan to the Mist Portal:</u>

- Go to __Location-> Live View__. Here it will show all the existing floorplans, if there are none then it will tell you to add the floorplan with a button.
<img width="731" alt="Screenshot 2023-04-15 at 8 26 32 PM" src="https://user-images.githubusercontent.com/122332297/232232555-c68cd442-fd37-4d93-8a4f-0399a120972d.png">


- To add a floor plan, click on the __"Add Floor Plan"__ or __"Import Floor Plan"__ button based on your requirements. You will be prompted to provide a name for the floor. Once you have entered the name, press __"Enter,"__, and you will be asked to upload the floor plan image. Simply drag and drop the image into the designated area and click on the __"Upload"__ button.
<img width="540" alt="Screenshot 2023-04-15 at 8 26 39 PM" src="https://user-images.githubusercontent.com/122332297/232232572-84a5fe71-919d-437b-8881-5ec656be39fa.png">


- The final step in configuring the floor plan is to add the PPM (pixels per meter) value. This indicates the distance in meters that each pixel on the floor plan represents.
    
## Position Access Points

Positioning the AP in the Mist Portal exactly as it is in the real world is crucial. Failing to do so will result in an inaccurate Mist Point.

<u>How to position APs in the floor plan in the <b>Mist Portal</b></u>

Go to __Location -> Live View -> Setup Floorplan__, from here, you can see the list of APs that are claimed to that site and move them around to wherever you want.

This is one of the examples of floor plans with AP installed.

<img width="601" alt="Screenshot 2023-04-15 at 8 26 46 PM" src="https://user-images.githubusercontent.com/122332297/232232592-96ab55a3-d677-4585-8a27-bdc85eb06344.png">


## Wayfinding Paths

Wayfinding paths can be created to help the location estimate gravitate towards the paths drawn out. The wayfinding paths can also be used by your app to draw the shortest route for wayfinding. To generate the path, we can use the Mist portal and define the route directly on the map. For that

- Go to Location -> Live View -> Choose the floor plan
- Click the __Wayfinding paths__ button
<img width="477" alt="Screenshot 2023-04-15 at 8 26 50 PM" src="https://user-images.githubusercontent.com/122332297/232232602-4307212f-6ede-48dc-b529-7e3fddd932db.png">

- You will see the following options:
<img width="265" alt="Screenshot 2023-04-15 at 8 26 54 PM" src="https://user-images.githubusercontent.com/122332297/232232612-16ebbbc8-3fb5-49ee-9fa3-e43119b56c0c.png">

- Draw paths in areas where there will be people walking and moving through; be sure to draw paths in every area where you intend to utilize the SDK clients. Make sure that all path segments are connected to each other.
<img width="310" alt="Screenshot 2023-04-15 at 8 26 59 PM" src="https://user-images.githubusercontent.com/122332297/232232619-f0b3a1b5-9b9a-45bd-8b50-2547c6395116.png">

For more, go through https://www.mist.com/documentation/adding-wayfinding-paths/.

## Virtual Beacons

vBeacons are a Mist-patented technology that enables the provision of proximity-related information. The advantage of vBeacons is that they can be placed anywhere on the floor plan without concerns about battery life or relocation issues. Similar to real beacons, ranging APIs can be used for vBeacons. It’s important to note that these do not act as stand-ins for real beacons and are only for proximity-related notification information. Meaning that placing these vBeacons on your floorplan will not help increase accuracy.

__To add the vBeacons,__
- Go to __Location->Live View->__ select the floor plan->click the __beacons and zones__
<img width="512" alt="Screenshot 2023-04-15 at 8 30 28 PM" src="https://user-images.githubusercontent.com/122332297/232232669-7b02012f-0cbc-4774-9fa5-08f1109508cc.png">

- Now the user can create and move the vBeacon wherever he wants. All the green circles are vBeacons.
<img width="334" alt="Screenshot 2023-04-15 at 8 27 05 PM" src="https://user-images.githubusercontent.com/122332297/232232694-1e353cfa-7e93-4bea-b953-15e40cad7a46.png">


- Furthermore, we have the flexibility to customize the beacon according to your requirements. If you wish to remove a beacon, you can choose the "__Remove__" option, or if you want to make any modifications to the beacon, you can select the "__Edit__" option.
<img width="330" alt="Screenshot 2023-04-15 at 8 27 09 PM" src="https://user-images.githubusercontent.com/122332297/232232706-fa801797-5392-4e7d-bd4c-6ee8c0058bf4.png">


- If you intend to edit a beacon, you should fill in the necessary details in the edit popup and save the changes. On the other hand, if you wish to delete a beacon, simply click the "__Delete__" button.
<img width="508" alt="Screenshot 2023-04-15 at 8 27 13 PM" src="https://user-images.githubusercontent.com/122332297/232232711-5f4103b5-d0e6-4829-a782-0f80942be72d.png">



## Zones

- A zone is a customized area defined on the Mist map that enables notifications to be sent to provide location-specific information to customers. We can send notifications when a user enters the specified zone in the Mist portal.
- To add zones, go to Location->Live View, select the floor plan, and click the beacons and zones.
- And click "Add Location Zone" and drag the area on the floor plan to create the zone.
- Refer to the highlighted area in the image for the zone.
<img width="282" alt="Screenshot 2023-04-15 at 8 27 18 PM" src="https://user-images.githubusercontent.com/122332297/232232716-94a229c9-3229-4747-ac6e-afe83d879977.png">
    
Similar to virtual beacons, we have options to edit and delete the zones.

## App Wakeup

App wakeup refers to the act of bringing the app back to an active state when it enters the range of a registered beacon. This feature is primarily related to the app itself and not the Mist SDK. However, you can initiate the SDK in the background when you receive the callback in the killed state and utilize it for analytics purposes instead of navigation or location.

In Android, we are using ALTBeacon to achieve AppWakeup.

<br> 

# Integration Steps:       

1. Import MistSDK

    _Java_:
    ```java 
    import com.mist.android.*; 
    ```
    _Kotlin_:
    ```kotlin
    import com.mist.android.*
    ```
    We can also import specific classes when needed. 

    ```java 
    import com.mist.android.IndoorLocationManager 
    import com.mist.android.IndoorLocationCallback 
    import com.mist.android.MapsListCallback 
    import com.mist.android.ZoneCallback 
    import com.mist.android.VirtualBeaconCallback 
    import com.mist.android.ClientInformationCallback
    import com.mist.android.external.config.LogLevel
    import com.mist.android.external.config.MistCallbacks
    import com.mist.android.external.config.MistConfiguration
    ```
    

2. Implement the current class with the IndoorLocationCallback interface. 
   
    _Java_:
    ```java 
    public class MistSdkManager implements IndoorLocationCallback{
       // 
    }  
    ```
    _Kotlin_:
    ```kotlin
    public class MistSdkManager: IndoorLocationCallback{
      //
    } 
    ```
3.  Override all the required methods as stated in the IndoorLocationCallback so that the app will compile without any issues. 
4.  Create and initialize the SDK with the Mobile SDK token that you get through the token creation process.
    
    _Java_:
    ```java 
    private IndoorLocationManager indoorLocationManager = IndoorLocationManager.INSTANCE;
    //in between statements 
    MistCallbacks mistCallbacks = new MistCallbacks() ;                                                           
    mistCallbacks.setIndoorLocationCallback(indoorLocationCallback);
    
    MistConfiguration mistConfiguration = new MistConfiguration(
           contextWeakReference.get(),
           <Access Token>,
           <Client_UUID>,                                                            
           LogLevel.INFO,
           true,
           BatteryUsage.HIGH_BATTERY_USAGE_HIGH_ACCURACY
    );
    
    indoorLocationManager.setMistCallbacks(mistCallbacks);
    ```
    _Kotlin_:
    ```kotlin
    private var indoorLocationManager =  IndoorLocationManager
    //in between statements 
    val mistCallbacks = MistCallbacks(
            indoorLocationCallback = indoorLocationCallback
    )

    val mistConfiguration = MistConfiguration(
            context = this,
            token = <Access Token>
    )

    indoorLocationManager.mistCallbacks = mistCallbacks 
    ```

    * Users can specify the required Log levels and Battery usage types in the mistConfiguration constructor. This is optional in Kotlin.

      <ins>Example:</ins>
      
      _Kotlin_:
      ```kotlin
      val mistConfiguration = MistConfiguration(
            context = this,
            token = <Access Token>,
            enableLog = true,
            logLevel = LogLevel.INFO,
            batteryUsage = BatteryUsage.MEDIUM_BATTERY_USAGE_MEDIUM_ACCURACY
      )
      ```
      
      **<ins>Log levels:</ins>**<br></br>
      The names of the different Log levels and their description are given below.
      
      | logLevel     | Description                                          |
      | ------------ | ---------------------------------------------------- |
      | DEBUG        | The DEBUG log level should be used for information that may be needed for diagnosing issues and troubleshooting or when running application in the test environment for the purpose of making sure everything is running correctly. |
      | INFO         | The standard log level indicating that something happened, the application entered a certain state.|
      | ERROR        | The log level that should be used when the application hits an issue preventing one or more functionalities from properly functioning.|
      | WARNING      | The log level that indicates that something unexpected happened in the application, a problem, or a situation that might disturb one of the processes.|
      | VERSBOSE     | Very detailed information, intended only for development.|


      **<ins>BatteryUsage types:</ins>**<br></br>
      The names of the different Battery Usage types and their description are given below.
      
      | batteryUsage                          | Description                                                      |
      | --------------------------------------| ---------------------------------------------------------------- |
      | LOW_BATTERY_USAGE_LOW_ACCURACY        | It consumes low battery power and gives the low accuracy.        |
      | MEDIUM_BATTERY_USAGE_MEDIUM_ACCURACY  | It uses moderate batery consumption and gives medium accuracy.   | 
      | HIGH_BATTERY_USAGE_HIGH_ACCURACY      | It uses high battery conumption and also gives the high accuracy.|

      
5. Start the location SDK. 
    
    _Java_:
    ```java
    indoorLocationManager.start(mistConfiguration);  
    ```
    _Kotlin_:
    ```kotlin
    indoorLocationManager.start(mistConfiguration) 
    ```

6. Once we have taken all the above steps, we will be able to get all the required information in the respective callbacks. 

7. There are roughly five callbacks available, and they are  
    <ol type ="a">
        <li>IndoorLocationCallback.</li>
        <li>ZoneCallback.</li>
        <li>MapsListCallback.</li>
        <li>VirtualBeaconCallback.</li>
        <li>ClientInformationCallback.</li>
    </ol>
    
8. Let's go through all of the callbacks in detail.
<br><br>
### IndoorLocationCallback
<u> Required methods to be overridden. </u>
      
      void onRelativeLocationUpdated(MistPoint relativeLocation) 
      void onMapUpdated(MistMap map)
  
<u>The optional method can be overridden on a need basis.</u>

       void onError(error: ErrorType, message: String)
       void onReceivedOrgInfo(String tokenName, String orgID)
       void onConnectionStatus(connectionStatus: ConnectionStatus)
       void onReceiveEvent(event : MistEvent)
       

<u>onRelativeLocationUpdated</u>

This method is a part of  _IndoorLocationCallback_ and must be overridden. 
The main purpose of this method is to provide _a relativeLocation_ of type _MistPoint_, which provides detailed information about the current location of the device. 

><center> MistPoint </center>

| Attribute    | Data Type    | Description                                          |
| ------------ | ------------ | ---------------------------------------------------- |
| x            | double       | X-coordinate of the MistPoint in the MistMap.        |
| y            | double       | Y-coordinate of the MistPoint in the MistMap.        |
| hasMotion    | boolean      | Indicates if the MistPoint has motion.               |
| speed        | double       | Speed of the MistPoint.                              |
| mstPointType | MSTPointType | Type of the MistPoint (Cloud, Device, or LastKnown). |
| latency      | double       | Latency of the MistPoint.                            |
| heading      | double       | Heading of the MistPoint.                            |
| map          | MistMap      | The MistMap that the MistPoint belongs to.           |
| lat          | double       | Latitude of the MistPoint in the real-world.         |
| lon          | double       | Longitude of the MistPoint in the real-world.        |

<u>Example:</u>

_Java_:
```java 
@Override 
public void onRelativeLocationUpdated(@NonNull MistPoint relativeLocation) { 
   Log.d("onRelativeLocationUpdated", "relativeLocation" + relativeLocation.toString()); 
} 
```
_Kotlin_:
```kotlin
 override fun onRelativeLocationUpdated(relativeLocation: MistPoint?) { 
   Log.d("onRelativeLocationUpdated", "relative location" + relativeLocation.toString()) 
} 
```

<u>onMapUpdated.</u>

   <ul> 
       <li>It will be triggered in the following situations.</li>
       <ul>
           <li>initially when the mobile receives relative location</li>
           <li>And the current floor plan has been changed (if the user moves from one floor to another).</li>
       </ul>
       <li>It is also the required method and should be overridden without fail.</li>
  </ul>

><center> MistMap </center>
| Name                  | Data Type           | Description                                                       |
| --------------------- | ------------------- | ----------------------------------------------------------------- |
| name                  | String              | The name of the map.                                              |
| type                  | String              | The type of the map.                                              |
| width                 | Integer             | The width of the map in pixels.                                   |
| height                | Integer             | The height of the map in pixels.                                  |
| widthM                | Double              | The width of the map in meters.                                   |
| heightM               | Double              | The height of the map in meters.                                  |
| ppm                   | Double              | The number of pixels per meter.                                   |
| id                    | String              | The unique ID of the map.                                         |
| siteId                | String              | The ID of the site that the map belongs to.                       |
| orgId                 | String              | The ID of the organization that the map belongs to.               |
| createdTime           | Integer             | The timestamp of when the map was created.                        |
| modifiedTime          | Integer             | The timestamp of when the map was last modified.                  |
| url                   | String              | The URL of the map.                                               |
| thumbnailUrl          | String              | The URL of the map's thumbnail image.                             |
| orientation           | Integer             | The orientation of the map.                                       |
| wayfinding            | Wayfinding          | The wayfinding information for the map.                           |
| latLongBR             | LatLong             | The latitude and longitude of the bottom right corner of the map. |
| latLongTL             | LatLong             | The latitude and longitude of the top left corner of the map.     |
| wayfindingPath        | MistPath            | The path information for the map's wayfinding.                    |
| sitesurveyPath        | ArrayList<MistPath> | The path information for the map's site survey.                   |
| wallPath              | MistPath            | The path information for the map's wall.                          |
| occupancyLimit        | long                | The occupancy limit for the map.                                  |
| intendedCoverageAreas | List                | A list of the intended coverage areas for the map.                |
| isLocked              | boolean             | Whether or not the map is locked.                                 |

><center> MistPath </center>
| Name       | Data Type      | Description                              |
| ---------- | -------------- | ---------------------------------------- |
| coordinate | String         | The coordinate of the MistPath.          |
| name       | String         | The name of the MistPath.                |
| nodes      | List<PathNode> | The list of nodes that make up the path. |
| pathID     | String         | The ID of the MistPath.                  |
><center> Wayfinding </center>
| Name       | Data Type  | Description                            |
| ---------- | ---------- | -------------------------------------- |
| default    | String     | The default wayfinding method.         |
| jibestream | Jibestream | The Jibestream wayfinding information. |
| micello    | Micello    | The Micello wayfinding information.    |
><center> Jibestream </center>
| Name         | Data Type | Description                                                      |
| ------------ | --------- | ---------------------------------------------------------------- |
| venueId      | String    | The ID of the Jibestream venue.                                  |
| mapId        | String    | The ID of the Jibestream map.                                    |
| ppm          | String    | The number of pixels per meter for the Jibestream map.           |
| clientId     | String    | The client ID for the Jibestream API.                            |
| clientSecret | String    | The client secret for the Jibestream API.                        |
| customerId   | String    | The customer ID for the Jibestream API.                          |
| endpointUrl  | String    | The endpoint URL for the Jibestream API.                         |
| mmpp         | String    | The mmpp value of the Jibestream map                             |
| id           | String    | The unique identifier of the Jibestream wayfinding configuration |
><center> Micello </center>
| Name            | Data Type       | Description                                                            |
| --------------- | --------------- | ---------------------------------------------------------------------- |
| accountKey      | String          | The account key of the map                                             |
| mapId           | String          | The ID of the map                                                      |
| scaleRatio      | Double          | The scale ratio of the map                                             |
| drawingId       | String          | The ID of the drawing in the map                                       |
| geoId           | Object          | The ID of the geographical location in the drawing                     |
| defaultLevelId  | String          | The ID of the default level in the map                                 |
| cid             | String          | The ID of the category associated with the drawing                     |
| did             | String          | The ID of the department associated with the drawing                   |
| lid             | String          | The ID of the level associated with the drawing                        |
| imageUrl        | String          | The URL of the image associated with the drawing                       |
| zoomLevel       | Object          | The zoom level of the map                                              |
| enablePOI       | Object          | Indicates if points of interest are enabled for the map                |
| transformParams | TransformParams | The parameters used for transforming the map image to its correct size |
><center> LatLong </center>
| Name | Data Type | Description                       |
| ---- | --------- | --------------------------------- |
| lat  | Double    | The latitude value of a location  |
| lng  | Double    | The longitude value of a location |
><center> PathNode </center>
| Name     | Data Type           | Description                                                                                                                                                              |
| -------- | ------------------- | ---------------|
| name     | String              | The name of the node.                                                                                                                                                    |
| position | NodePosition        | The position of the node.                                                                                                                                                |
| edges    | Map<String, String> | A map containing the edges of the node. The keys are the IDs of the nodes that are connected to this node, and the values are the IDs of the edges connecting the nodes. |
><center> NodePosition </center>
| Name | Data Type | Description                            |
| ---- | --------- | -------------------------------------- |
| x    | double    | The X-coordinate of the node position. |
| y    | double    | The Y-coordinate of the node position. |
><center> TransformParams </center>
| Name      | Data Type    | Description                                      |
| --------- | ------------ | ------------------------------------------------ |
| lid       | Integer      | Level ID                                         |
| transform | List<Double> | List of transformation parameters                |
| did       | Integer      | Drawing ID                                       |
| mercToNat | List<Double> | List of mercator-to-native transformation values |
| cid       | Integer      | Coordinate ID                                    |

<u>Example:</u>

_Java_:
```java 
@Override 
public void onMapUpdated(@NonNull MistMap map) { 
   Log.d("onMapUpdated", "current map detail" + map.toString()); 
} 
```
_Kotlin_:
```kotlin
override fun onMapUpdated(map: MistMap?) { 
   Log.d("onMapUpdated", "current map detail" + map.toString()) 
} 
```

<u>onError.</u>

This method will get called if the SDK faces any error rather than getting any positive response. And it will help us by giving us two values.
1. errorMessage of type String,
2. errorType of type ErrorType Enum.

><center> ErrorType </center>
| Error                  | Description                                               |
| ---------------------- | --------------------------------------------------------- |
| EMPTY_SDK_TOKEN        | The SDK token provided is empty or null                   |
| INCORRECT_SDK_TOKEN    | The SDK token provided is incorrect or invalid            |
| FAILED_TO_ENROLLED     | There was an error in enrolling the device                |
| EXCEPTION_OCCURRED     | An exception occurred while processing the request        |
| JMAP_CONFIG_ERROR      | There was an error in the JMAP configuration              |
| JMAP_DATA_ERROR        | There was an error in the JMAP data                       |
| MICELLO_RELATED_ERROR  | There was an error related to Micello                     |
| SDK_NOT_STARTED        | The SDK was not started                                   |
| NULL_RESPONSE          | The server returned a null response                       |
| EMPTY_RESPONSE         | The server returned an empty response                     |
| NO_BEACONS_DETECTED    | No beacons were detected                                  |
| AUTH_FAILURE           | Authentication failed                                     |
| SERVER_OVERLOADED      | The server is overloaded and unable to handle the request |
| NO_CONNECTION_TO_CLOUD | There is no connection to the cloud                       |
<br>

<u>Example:</u>

_Java_:
```java
@Override 
public void onError(@NonNull ErrorType error, @NonNull String message) { 
  // Handle the Error cases here 
   Log.d("onError", "Error Type" + error.toString()+ "And Error message is :" + message); 
} 
```
_Kotlin_:

```kotlin
override fun onError(error: ErrorType?, message: String?) { 
   // Handle the Error cases here 
   Log.d("onError", "Error Type" + error.toString() + "And Error message is :" + message) 
} 
```

<u>onReceivedOrgInfo</u>

This method will get called if the SDK can successfully authenticate our organization with an access token.
It will give the following values:
1. __TokenName__ of type __String__.
2. __OrgID__ of type __String__.

<u>Example:</u>

_Java_:

```java 
@Override 
public void onReceivedOrgInfo(@NonNull String tokenName, @NonNull String orgID) { 
   IndoorLocationCallback.super.onReceivedOrgInfo(tokenName, orgID); 
   Log.d("onReceivedOrgInfo", "Token Name" + tokenName + "And Org ID :" + orgID); 
} 
```
_Kotlin_:

```kotlin
override fun onReceivedOrgInfo(tokenName: String?, orgID: String?) { 
   super.onReceivedOrgInfo(tokenName, orgID) 
   Log.d("onReceivedOrgInfo", "Token Name" + tokenName + "And Org ID :" + orgID) 
} 
```

<u>onConnectionStatus</u>

This method will get called if the SDK is successfully connected. It will give the value connectionStatus of type **ConnectionStatus** Enum.

<u>Example:</u>

_Java_:

```java 
@Override 
public void onConnectionStatus(@NonNull ConnectionStatus connectionStatus) {
   Log.d("onConnectionStatus",connectionStatus.toString());
}
```

_Kotlin_:

```kotlin
override fun onConnectionStatus(connectionStatus: ConnectionStatus) {
   Log.d("onConnectionStatus", connectionStatus.toString())
}
```

<u>onReceiveEvent</u>

In this method, user can call all the methods of IndoorLocationCallback, ZoneCallback, MapsListCallback, VirtualBeaconCallback, ClientInformationCallback. Instead of overidden all methods for a specific callback, user can use required methods.

<u>Example:</u>

_Java_:

```java
@Override
public void onReceiveEvent(@NonNull MistEvent event) {
   if(event instanceof OnReceivedClientInfo){
      Log.d("OnReceivedClientInfo", "Client " + ((OnReceivedClientInfo) event).getClient());
   }
   else if (event instanceof OnMapUpdate){
      Log.d("OnMapUpdate", "current map detail" + ((OnMapUpdate) event).getMap());
   }
   else if (event instanceof OnRelativeLocationUpdate){
      Log.d("OnRelativeLocationUpdate", "relativeLocation" + ((OnRelativeLocationUpdate) event).getPoint());
   }
   else if (event instanceof onReceivedOrgInfo){
      Log.d("onReceivedOrgInfo", "Token Name" + ((onReceivedOrgInfo) event).getTokenName() + "And org ID :" + ((onReceivedOrgInfo) event).getOrgID());
   }
   else if (event instanceof OnError){
      Log.d("OnError", "Error type " + ((OnError) event).getError());
   }
   else if(event instanceof OnMessage){
      Log.d("OnMessage", "sdk status" + ((OnMessage) event).getMessage());
   }
   else if (event instanceof OnReceivedAllMaps){
      for (MistMap map : ((OnReceivedAllMaps) event).getMaps()){
         Log.d("Map Name", map.toString());
      }
   }
   else if (event instanceof OnEnterZone){
      Log.d("OnEnterZone", "region " + ((OnEnterZone) event).getZone());
   }
   else if (event instanceof OnExitZone){
      Log.d("OnExitZone", "region " + ((OnExitZone) event).getZone());
   }
   else if (event instanceof OnUpdateVirtualBeaconList) {
      if(((OnUpdateVirtualBeaconList) event).getVirtualBeacons()!=null){
         for(MistVirtualBeacon vbeacon : ((OnUpdateVirtualBeaconList) event).getVirtualBeacons()){
            Log.d("OnUpdateVirtualBeaconList", vbeacon.toString());
         }
      }
   }
   else if (event instanceof OnRangeVirtualBeacon){
      Log.d("OnRangeVirtualBeacon", "ranging beacon " + ((OnRangeVirtualBeacon) event).getVirtualBeacon());
   }
}
```

_Kotlin_:

```kotlin
override fun onReceiveEvent(event: MistEvent) {
   when(event){
      is MistEvent.OnReceivedClientInfo ->{
         Log.d("OnReceivedClientInfo", "Client:" + event.client.toString())
      }
      is MistEvent.OnMapUpdate -> {
         Log.d("OnMapUpdate", "current map detail" + event.map.toString())
      }
      is MistEvent.OnRelativeLocationUpdate -> {
         Log.d("OnRelativeLocationUpdate", "relativeLocation" + event.point.toString())
      }
      is MistEvent.onReceivedOrgInfo -> {
         Log.d("onReceivedOrgInfo", "Token Name" + event.tokenName + "And Org ID :" + event.orgID)
      }
      is MistEvent.OnError -> {
         Log.d("OnError", "Error" + event.error.toString() )
      }
      is MistEvent.OnMessage -> {
         Log.d("OnMessage", "SDK status" + event.message.toString())
      }
      is MistEvent.OnReceivedAllMaps -> {
         for (map in event.maps){
            Log.d("Map Name", map.toString())
         }
      }
      is MistEvent.OnEnterZone -> {
         Log.d("OnEnterZone", "region" + event.zone.toString())
      }
      is MistEvent.OnExitZone -> {
         Log.d("OnExitZone", "region" + event.zone.toString())
      }
      is MistEvent.OnUpdateVirtualBeaconList -> {
         if(event.virtualBeacons!=null) {
            for (vbeacon in event.virtualBeacons){
               Log.d("OnUpdateVirtualBeaconList", vbeacon.toString())
            }
         }
      }
      is MistEvent.OnRangeVirtualBeacon -> {
         Log.d("OnRangeVirtualBeacon", "ranging beacon" + event.virtualBeacon.toString())
      }
   }
}
```

**Note:** All the methods and their attributes are described in their respective callbacks.

#### <u>ZoneCallback.</u>

As we already went through, a zone is a custom area defined on the Mist map to get notification to provide vicinity-related information to your customer. And this callback will get triggered when a device enters/exits the defined zone area in the Mist portal.  

- ```kotlin 
    void didEnterZone(MistZone mistZone);
    ```
- ```kotlin 
    void didExitZone(MistZone mistZone);
    ```

<u>didEnterZone</u>

This callback will be triggered when the app enters our monitoring region (the area we marked as a zone in our MistMap).

<u>Example:</u>
_Java_:
```java 
@Override
public void didEnterZone(@NonNull MistZone mistZone) {
   Log.d("didEnterZone", "region" + mistZone.toString());
}
```
_Kotlin_:
```kotlin
override fun didEnterZone(mistZone: MistZone?) {
   Log.d("didEnterZone", "region" + mistZone.toString())
}
```

<u>didExitZone</u>

This callback will be triggered when the app exits our monitoring region (the area we marked as a zone in our MistMap).
Both above methods give us a __mistZone__ object of type __MistZone.__

<u>Example:</u>

_Java_:
```java 
@Override
public void didExitZone(@NonNull MistZone mistZone) {
   Log.d("didExitZone", "region" + mistZone.toString());
}
```
_Kotlin_:
```kotlin
override fun didExitZone(mistZone: MistZone?) {
   Log.d("didExitZone", "region" + mistZone.toString())
}
```

> Note: Both methods are optional, which means that there is no need to override if a class conforms to ZoneCallback.

<br>

><center> MistZone </center>
| Name           | Data Type    | Description                                        |
| -------------- | ------------ | -------------------------------------------------- |
| timestamp      | String       | The timestamp of the zone event                    |
| origin         | Integer      | The origin of the zone event                       |
| level          | Integer      | The level of the zone event                        |
| recipient      | String       | The recipient of the zone event                    |
| recipientID    | Object       | The ID of the recipient of the zone event          |
| name           | String       | The name of the zone event                         |
| userID         | String       | The user ID associated with the zone event         |
| orgID          | String       | The organization ID associated with the zone event |
| siteID         | String       | The site ID associated with the zone event         |
| mapID          | String       | The map ID associated with the zone event          |
| clientType     | String       | The client type associated with the zone event     |
| isRandom       | Boolean      | Whether the zone event is random or not            |
| zoneID         | String       | The zone ID associated with the zone event         |
| zonePosition   | ZonePosition | The position of the zone                           |
| trigger        | String       | The trigger associated with the zone event         |
| time           | String       | The time of the zone event                         |
| sinceTime      | String       | The time since the zone event                      |
| timeEpoch      | Integer      | The epoch time of the zone event                   |
| sinceTimeEpoch | Integer      | The epoch time since the zone event                |
| sessionID      | String       | The session ID associated with the zone event      |
| duration       | Integer      | The duration of the zone event                     |
<br>


><center> ZonePosition </center>
| Name | Data Type | Description                           |
| ---- | --------- | ------------------------------------- |
| x    | Double    | The x coordinate of the zone position |
| y    | Double    | The y coordinate of the zone position |
| z    | Double    | The z coordinate of the zone position |


### <u>MapsListCallback.</u>

```kotlin
void didReceivedAllMaps(ArrayList<MistMap> mistMaps);
```
1. This callback will give us maps for all sites in the entire organization. It gives us the __array of maps__, which is supposed to be of the __MistMap__ type (properties were explained in detail in the onMapUpdated callback explanation).
2. And it is a mandatory method to be overridden if the class wants to conform to __MapsListCallback__.

<u>Example:</u>

_Java_:
```java 
@Override
public void didReceivedAllMaps(ArrayList<MistMap> mistMaps) {
   this.availableMaps = mistMaps;
}

```
_Kotlin_:
```kotlin
override fun didReceivedAllMaps(mistMaps: ArrayList<MistMap>?) {
   this.availableMaps = mistMaps
}
```

### <u>VirtualBeaconCallback.</u>

As we already know, vBeacons can provide proximity-related information, and the good thing is that you can move this vBeacon wherever you want to place it on your floorplan and never have to worry about any battery or relocation problems. It will work the same way as a physical beacon. 

<u>Required methods to be overridden.</u>

1. didRangeVirtualBeacon
    ```java
    void didRangeVirtualBeacon (MistVirtualBeacon mistVirtualBeacon);
    ```
    Using this callback, we can get the current ranging beacon around us.

<u>Example:</u>

_Java_:
```java 
@Override
public void didRangeVirtualBeacon(@NonNull MistVirtualBeacon mistVirtualBeacon) {
   Log.d("didRangeVirtualBeacon", "ranging beacon" + mistVirtualBeacon.toString());
}
```
_Kotlin_:
```kotlin
   override fun didRangeVirtualBeacon(mistVirtualBeacon: MistVirtualBeacon?) {
   Log.d("didRangeVirtualBeacon", "ranging beacon" + mistVirtualBeacon.toString())
}
```

<u>Optional method can be overridden on a need basis.</u>

1.  onVirtualBeaconListUpdated

    It will return all the available virtual beacons placed on the floorplan whenever their position and other details are changed from the Mist portal.

    

    ```kotlin
    void onVirtualBeaconListUpdated(MistVirtualBeacon[] virtualBeacons);
    ```


<u>Example:</u>

_Java_:
```java 
@Override
public void onVirtualBeaconListUpdated(MistVirtualBeacon[] virtualBeacons) {
   this.availablevBeacons = virtualBeacons;
}
```
_Kotlin_:
```kotlin
override fun onVirtualBeaconListUpdated(virtualBeacons: Array<MistVirtualBeacon?>?) {
   this.availblevBeacons = virtualBeacons
}
```
It returns the object or array of objects of the type __MistVirtualBeacon.__

<u>Properties of MistVirtualBeacon</u>

><center> MistVirtualBeacon </center>
| Name           | Data Type      | Description                                               |
| -------------- | -------------- | --------------------------------------------------------- |
| orgID          | String         | ID of the organization where the virtual beacon belongs   |
| siteID         | String         | ID of the site where the virtual beacon belongs           |
| mapID          | String         | ID of the map where the virtual beacon is located         |
| vbID           | String         | ID of the virtual beacon                                  |
| vbUUID         | String         | UUID of the virtual beacon                                |
| vbMajor        | Long           | Major value of the virtual beacon                         |
| vbMinor        | Long           | Minor value of the virtual beacon                         |
| power          | String         | Power status of the virtual beacon                        |
| power_mode     | String         | Power mode of the virtual beacon                          |
| message        | String         | Message associated with the virtual beacon                |
| created_time   | Long           | Timestamp when the virtual beacon was created             |
| modified_time  | Long           | Timestamp when the virtual beacon was last modified       |
| tag_id         | String         | Tag ID associated with the virtual beacon                 |
| name           | String         | Name of the virtual beacon                                |
| url            | String         | URL associated with the virtual beacon                    |
| position       | BeaconPosition | Position of the virtual beacon in 3D space                |
| additionalInfo | AdditionalInfo | Additional information associated with the virtual beacon |
<br>

><center> BeaconPosition </center>
| Name | Data Type | Description                                 |
| ---- | --------- | ------------------------------------------- |
| x    | Double    | X-coordinate of the virtual beacon position |
| y    | Double    | Y-coordinate of the virtual beacon position |
| z    | Double    | Z-coordinate of the virtual beacon position |
<br>

><center> AdditionalInfo </center>
| Name        | Data Type | Description                                                               |
| ----------- | --------- | ------------------------------------------------------------------------- |
| userID      | String    | ID of the user associated with the virtual beacon                         |
| clientType  | String    | Type of the client device used to detect the virtual beacon               |
| isRandom    | Boolean   | Flag indicating if the virtual beacon was detected randomly               |
| proximity   | String    | Proximity status of the virtual beacon                                    |
| distance    | Double    | Distance of the virtual beacon from the client device                     |
| rssi        | Double    | Received Signal Strength Indication of the virtual beacon                 |
| timestamp   | String    | Timestamp when the virtual beacon was detected                            |
| orientation | Long      | Orientation of the client device when the virtual beacon was detected     |
| direction   | String    | Direction of the client device when the virtual beacon was detected       |
| timeEpoch   | Long      | Epoch time when the virtual beacon was detected                           |
| timezone    | String    | Timezone of the client device when the virtual beacon was detected        |
| tzoffset    | Long      | Timezone offset of the client device when the virtual beacon was detected |
| origin      | Long      | Origin ID of the virtual beacon                                           |
| level       | Long      | Level ID of the virtual beacon                                            |
| recipient   | String    | Recipient of the virtual beacon message                                   |
| recipientID | Object    | ID of the recipient of the virtual beacon message                         |
<br>


9. And finally, we simply call the stop function in the indoor Location manager to stop the SDK.
    
    a. _Java_: `indoorLocationManager.stop();`

    b. _Kotlin_: `indoorLocationManager.stop()`
<br>
<br>


# Methods Available in IndoorLocationManager
    1. public void start(mistConfiguration);
    2. public void stop();
    3. public void setVirtualBeaconCallback(VirtualBeaconCallback virtualBeaconCallback);
    4. public void setZoneCallback(ZoneCallback zoneCallback);
    5. public void setMapsListCallback(MapsListCallback mapCallback);
    6. public List<Node> getWayFindingPathTo(Position destination);
    7. public static String getMistUUID(Context context);
    8. public static void clearSavedUUID(Context context);
    9. public void saveClientInformation(String clientName, ClientInformationCallback clientInformationCallback);
    10. public void getClientInformation(ClientInformationCallback clientInformationCallback);

## 1. start

<ul>
    <li> This method will start the Mist SDK.</li>
    <li>It will take an IndoorLocationCallback as a parameter.  </li> 
    <li> And it returns void.</li>
    <li>Usage:</li>
</ul>
<br> 


- Java:
    ```java
    indoorLocationManager.setMistCallbacks(mistCallbacks);
    indoorLocationManager.start(mistConfiguration);
    ```
- Kotlin:
    ```kotlin
    private var indoorLocationManager =  IndoorLocationManager
    indoorLocationManager.mistCallbacks = mistCallbacks
    indoorLocationManager.start(mistConfiguration)
    ```

## 2. stop

<ul>
    <li>This method will stop MistSDK.</li>
    <li> It doesn’t take any arguments and returns void. </li> 
    <li>Usage:</li>
</ul>
<br> 


- Java:
    ```Java
    indoorLocationManager.stop();
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.stop()
    ```
## 3. setVirtualBeaconCallback
* It helps us set up VirtualBeacon callback support for our class. 
* The class using this method should implement the VirtualBeaconCallback.
* Usage:
- Java:
    ```Java
    indoorLocationManager.setVirtualBeaconCallback(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.setVirtualBeaconCallback(this)
    ```

## 4. setZoneCallback
* It helps us set up zone callback support for our class. 
* The class using this method should implement ZoneCallback.
* Usage:

- Java:
    ```Java
    indoorLocationManager.setZoneCallback(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.setZoneCallback(this)
    ```
## 5. setMapListCallback
* It helps us set up MapListcallback support for our class. 
* The class using this method should implement MapListCallback.
* Usage:

- Java:
    ```Java
    indoorLocationManager.setMapsListCallback(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.setMapsListCallback(this)

## 6. getWayfindingPathTo.

<ul>
    <li>This method will return a list of nodes to be traversed when we want to draw the path towards the destination. </li>
    <li>We should pass the destination (an object of type Position) as an argument.</li> 
    <li>It will return a sequence of nodes to be traversed in an array format of type <b>[Node]</b>.</li>
    <li>Usage:</li>
</ul>
<br> 


- Java:
    ```java
    List<Node> nodes = indoorLocationManager.getWayFindingPathTo(new Position(10.0,10.0));
    ```
- Kotlin:
    ```kotlin
   var nodes = indoorLocationManager.getWayFindingPathTo(Position(10.0,10.0))
    ```

## 7. getMistUUID.

* MistUUID is the unique user ID provided to the user who is in the session.  
* This method will give us the current Mist user UUID from the server.  
* This is a class method, so invocation should be via the name of the class. It's like invoking a static method with a reference to a class name.  
* It doesn’t need any arguments.  
* It returns a unique identifier of type String to the caller function.
* Usage

<br> 


- Java:
    ```java
    String uniqueUserID = IndoorLocationManager.getMistUUID(this);
    ```
- Kotlin:
    ```kotlin
   var uniqueUserID = IndoorLocationManager.getMistUUID(this)
    ```

## 8. clearSavedUUID.

* If the user wants to remove the user reference id for some reason, they can use the clearSavedUUID() method.  
* It will clear the current session of the user from the backend. And the user can call getMistUUID() again if he wishes to create and get a new id for the current user.  
* It doesn’t take need arguments.  
* Usage:  

- Java:
    ```java
    IndoorLocationManager.clearSavedUUID(this);
    ```
- Kotlin:
    ```kotlin
    IndoorLocationManager.clearSavedUUID(this)
    ```

## 9. saveClientInformation.

* This method saves the client information to the Mist server (the client is the current user in the session).  
* The user can send his name to the server via this method, and the SDK will invoke the API to update the username on the server. After this process, we can easily find the user on the map via this name.  
* It takes the username and the ClientInformationCallback as parameters. It doesn’t return anything. Since this is an asynchronous function, we use ClientInformationCallback to get the result from the server.
* Usage: 

- Java:
    ```java
    indoorLocationManager.saveClientInformation("<username>",this);
    ```
- Kotlin:
    ```Kotlin
    indoorLocationManager?.saveClientInformation(" <username> ", with: self)
    ```
* and the result will be returned in ClientInformationCallback.

## 10 - getClientInformation.

<ul>
    <li>It fetches the client information from the server and returns it to the application in the form of **ClientInformationCallback** </li>
    <li>Usage:</li>
</ul>
<br> 

- Java:
    ```java
    indoorLocationManager.getClientInformation(this);
    ```
- Kotlin:
    ```kotlin
    indoorLocationManager.getClientInformation(this)
    ```

## ClientInformationCallback.

1. public void onSuccess(String clientName);
2. public void onError(ErrorType error, String message);

<u>OnSuccess</u>
<br>

1. It will be triggered upon the success of the updating process.
2. It will give us the updated client name. 

- Java:
    ```java
    @Override
    public void onSuccess(String clientName) {
       Log.d("onSuccess", "Client Name "+clientName);
    }
    ```
- Kotlin:
    ```kotlin
    override fun onSuccess(clientName: String?) {
      Log.d("onSuccess", "Client Name $clientName")
    }
    ```

<u>OnError</u>
<br>

1. This will be triggered if there is a failure in the updating process.
2. It will help us by giving us two values:
    - errorMessage of type __String__,
    - errorType of type __ErrorType__ Enum.
    - (For error type, please go through the list of errors mentioned in the table in the __onError__ section in IndoorLocationCallback.)

- Java:
   ```java
   @Override
   public void onError(@NonNull ErrorType error, @NonNull String message) {
      // Handle the Error cases here
       Log.d("onError", "Error Type" + errorType.toString()+ "And Error message is :" + errorMessage);
   }
   ```
- Kotlin:
    ```kotlin
    override fun onError(error: ErrorType?, message: String?) {
       // Handle the Error cases here
       Log.d("onError", "Error Type" + errorType.toString() + "And Error message is :" + errorMessage)
    }
    ```






<br> 





