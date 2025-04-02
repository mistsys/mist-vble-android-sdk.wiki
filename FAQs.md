# FAQs:

1. __How to obtain the MistUUID from the SDK?__

```java
 String uuid = indoorLocationManager.clientUUID;
```


2. __How can I try and test the Mist indoor location accuracy without building an App?__ 
    
    We have an application for testing purposes called Mist Experience and it is available in the 
    play store and Appstore.

3. __How can we get the response of Mist SDK?__

    Using `onReceiveEvent()`, which is part of `IndoorLocationCallback`, you can access all the required parameters within the respective events under `onReceiveEvent(event : MistEvent)`.

    for more: [Mist Events](home#mist-events)


4. __Will `OnRelativeLocationUpdate` event return beacon information when there are no active beacons?__

    No, `OnRelativeLocationUpdate` won't get called if there are no available beacons.

5. __What will be the output of `OnRelativeLocationUpdate`?__

- It returns the object of type MistPoint which has (x, y) position and other information of the device in map (Floor plan).
- For more insight on properties of MistPoint go through the MistPoint property table mentioned in [Mist Events](home#mist-events)

6. __How can we get the Map uploaded to Mist Portal?__

- We can get via the event `OnMapUpdate`.
- It returns the object of type MistMap with map URL and its width, height in pixel as well as meter.
- For more insight on properties of MistMap go through the MistPoint property table mentioned in [Mist Events](home#mist-events)


7. __What to do with MistMap and MistPoint we got from `OnMapUpdate` and `OnRelativeLocationUpdate` event?__

    Consider that we are going to create a blue dot experience, for that two important requirement is
    1.  MistMap 
    2.  MistPoint
    
   Our task is to place the blue dot on the `MistMap` at the `(x, y)` position provided by `MistPoint`. This is one use case, It may vary depending on different scenarios.

8. __When will onError Will get triggered and what are the different types of errors?__
    -   When our SDK couldn't be able to generate the required output, it will trigger onError event under `didReceive`.
    -   And there are the errors defined in SDK they are 
         1. missingURL            
         2. jsonEncodingFailed    
         3. customeEncodingFailed 
         4. invalidToken          
         5. invalidRequest        
         6. hostEnvironmentIsNil  
         7. unknownHost           
         8. valueIsMissing        
         9. notConnected          
         10. mapDataNotAvailable   
         11. getInstanceNotCalled  
         12. jmapConfigMissing     
         13. failedToEnroll        
         14. noBleFound            
         15. operationalFileRelated
         16. noMistBeacon         
    -   Plese go through the explanation of onError in [Mist Events](home#mist-events)

9. __Where to upload the floorplan?__

    You are supposed to upload the floor plan in Mist portal. It was clearly mentioned above topics. Please take a look at it.

10. __Is that mandatory to update all the floor plans of the building?__
    - Our SDK will provide x and y and other properties which tell us the exact location of the user and that is termed as MistPoint. But since our SDK Could not be able to provide 3rddimensional co-ordinate (because map itself is just a two-Dimensional image), It is very mandatory to upload all the available floor plans, (Ex: there might be two people standing at same (x, y) position but on the different floor)
    - So, the (x, y, from the SDK are relative to the floor plan that is the reason that we are mentioning the location from the MistSDK as a relativeLocation.

11. __Can an organization have more than one token?__
    - Yes, there can be a N Number of tokens available for a single organization, but literally they are just synonyms - it means that we can use any of the tokens to authorize the app which is trying to use our SDK.
    - All the organizations which are registered with Mist will have their unique Identifier.
    
    ___Note__: QR can be usable if the user wants to generalize their application with different organizations._

12. __What are the different approaches to authenticate via Access token?__
    - We can directly embed that Access token in our app, if we don’t want to generalize the app.
    - But if we want to generalize, we can create a QR with a token and the mobile app just scans the token and switches the organization.

13. __What are the available options for Access Token in Organization menu in Mist Portal?__

    There are two in portal in Access token section
    1. To view the QR of the Access token.
    2. Delete the token.


14. __What is ppm and the use?__

    PPM is pixels per meter. It mentions how many meters a single pixel covers. If we want to get the exact pixel values, we have to multiply the Mist point (x, y) with ppm.

15. __What is the necessity to add AP to the floor map?__

    - We are somehow going to illustrate the exact position of the device in the building to the floor plan. So, there must be a communication point which converts the exact position of the real floor to the floor plan. That can be done with the help of AP.
    - If we update the correct location of AP to Mist portal, Mist will have the position of AP in its DB. And based on the signal strength relative to the AP, SDK generates the accurate Position of the device.

16. __Do we use Eddystone alone in our SDK? Or do we use both iBeacon as well as Eddystone?__

    - We only use Eddystone beacons for the scanning process. And all our AP will only transmit Eddystone UID beacons.
    - The iBeacon only used when there is a need of app wakeup

17. __Can android scan iBeacon?__

    Yeah, android can iBeacon and iOS can also be capable of scanning Eddystone beacons. We should use the Core Bluetooth framework of each platform to achieve this.

18. __How effective is vBeacon and how we can be able to achieve vBeacon?__
    - VBeacon is the patented technology of the Mist. The best part of vBeacon is, it completely replaces all the disadvantages of physical beacon. because it is not existing in the RealWorld at all.
    - There are two things here:<br><br>
        i. Mist server is completely aware of the current location of the device.<br>
        ii. And we mark a specified point (vBeaconX, vBeaconY) in the mistMap and make an illusion that there is a beacon at this position, and we even provide the coverage strength for the vBeacon.<br>
        iii. So, when the user gets closer to the coverage area of the (vBeaconX, vBeaconY) position. We can get an illusion of the beacon’s presence,<br>
        iv. There is no need of Physical maintenance for this beacon. We can move wherever we want based on the need.


19. __Explain Wayfinding with example?__

    This will be the best use case of way finding. [Wayfinding Use Case.](https://www.mist.com/documentation/wayfinding-use-case/)

 
For more information refer here: [Mist SDK FAQs](https://www.mist.com/documentation/mist-sdk-faq/)

