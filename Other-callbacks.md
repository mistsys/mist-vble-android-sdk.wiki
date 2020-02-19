### Other Callbacks

#### onLocationUpdated: 
```
public void onLocationUpdated(LatLng location, MSTMap[] maps, SourceType locationSource, Date dateUpdated);
```

This method returns the updated location of the mobile client (as a point (X, Y) measured in meters from the map origin, i.e., relative X, Y).

#### onMapUpdated: 
```
public void onMapUpdated(MSTMap map, Date dateUpdated);
```

This method returns the updated map for the organization.

#### onBeaconDetected: 
```
public void onBeaconDetected(MSTBeacon[] beaconArray, String region, Date dateUpdated);
```

This method returns the ArrayList of beacons that were found in the region of the registered organization.

#### onBeaconListUpdated: 
```
public void onBeaconListUpdated(HashMap<String, HashMap<Integer, Integer[]>> beaconList, Date dateUpdated);
```

This method returns a HashMap of beacons with UUID as the key, that is found in the organization.

#### onPressureUpdated: 
```
public void onPressureUpdated(double pressure, Date dateUpdated);
```

This method returns the updated pressure when available to the app. The pressure will be a double measured in millibars.

#### onBeaconDetected: 
```
public void onBeaconDetected(JSONArray jsonArray, Date date);
```

This method returns the JSONArray of beacons that were heard in a second.

#### onVirtualBeaconListUpdated: 
```
public void onVirtualBeaconListUpdated(MSTVirtualBeacon[] virtualBeacons, Date dateUpdated);
```

This method returns an array of virtual beacons associated with the current map of the Organization.

#### onClientInformationUpdated: 
```
public void onClientInformationUpdated(String clientName);
```

This method returns clientName information

#### onMistErrorReceived: 
```
public void onMistErrorReceived(String message, Date date);
```

This method notifies the host application about any errors encountered.

#### onMistRecommendedAction: 
```
public void onMistRecommendedAction(String message);
```

This method notifies the host application about any actions that need to be taken.
#### receivedLogMessageForCode:
```
public void receivedLogMessageForCode(String message, MSTCentralManagerStatusCode code);
```

This method notifies the host application about the status of the MSTCentralManager.

#### receivedVerboseLogMessage:
```
public void receivedVerboseLogMessage(String message);
```

This method notifies the host application about the verbose state of the MSTCentralManager status.