##Enabling debug mode
To enable debug mode use following code before initialisation
```objective-c
[Appodeal setDebugEnabled: YES]
```
##Enabling test mode
To enable test mode use following code before initialisation
```objective-c
[Appodeal setTestingEnabled: YES]
```
##Checking if ad is loaded
To check if skippable video is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleSkippableVideo];
```
To check if rewarded (non skippable) is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleRewardedVideo];
```
##Enabling or disabling automatic caching
 
To disable automatic caching for skippable videos use, as default it's enabled: 
```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeSkippableVideo];
``` 
To disable automatic caching for rewarded videos use, as default it's enabled:
 ```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeRewardedVideo];
``` 
##Disabling networks
```objective-c
[Appodeal disableNetworkForAdType:AppodealAdTypeRewardedVideo name:kAppodealAppLovinNetworkName];
```
##Set Framework
```objective-c
[Appodeal setFramework:AppodealFrameworkNative];
```