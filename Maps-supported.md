### Maps Supported
* Mist map (Map type: Jpeg, png, gif)
* Jibestream
* Micello

Conversion from Mist coordinates to other maps Jibestream :

```
jibestreamX = (mistX *1000)/mmpp 
jibestreamY = (mistY *1000)/mmpp
```

Where mmpp is MilliMeterPerPixel which is specific to map and will be provided by jibestream itself
