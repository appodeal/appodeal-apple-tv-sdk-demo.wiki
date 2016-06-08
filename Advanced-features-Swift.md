##Enabling debug mode
To enable debug mode use following code before initialisation
```swift
    Appodeal.setDebugEnabled(YES)
```
##Enabling test mode
To enable test mode use following code before initialisation
```swift
    Appodeal.setTestingEnabled(true)
```
##Checking if ad is loaded

To check if skippable video is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.SkippableVideo)
```
To check if rewarded (non skippable) is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.RewardedVideo)
```
##Enabling or disabling automatic caching

To disable automatic caching for skippable videos use, as default it's enabled: 
```swift
    Appodeal.setAutocache(NO, types: AppodealAdType.SkippableVideo)
``` 
To disable automatic caching for rewarded videos use, as default it's enabled:
 ```swift
     Appodeal.setAutocache(NO, types: AppodealAdType.RewardedVideo)
``` 

##Disabling networks
```swift
    Appodeal.disableNetworkForAdType(AppodealAdType.RewardedVideo name: kAppodealAppLovinNetworkName)
```     
Available parameters are state in AppodealNetworkNames.h.

Should be used before SDK initialization.

##Disabling networks for ad type
     
Disabling specified network for specified adTypes. Example:

```swift
    Appodeal.disableNetworkForAdType(AppodealAdType.Video | AppodealAdType.RewardedVideo
                              name: kAppodealAppLovinNetworkName)
```   
Should be used before SDK initialization.