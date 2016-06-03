# Appodeal TVOS SDK   
![](https://img.shields.io/badge/version-v1.0.0-brightgreen.svg) [![](https://img.shields.io/badge/download-here-red.svg)](https://bit.ly/24m7Gek)  

Thanks for taking a look at Appodeal! We take pride in having an easy-to-use, flexible monetisation solution that works across multiple platforms.

Sign up for an account at [http://appodeal.com/](http://appodeal.com/).

## Integrating the Appodeal SDK Objective-C projects

[**Getting Started for Objective-C projects**](https://github.com/appodeal/appodeal-apple-tv-sdk-demo/wiki/Getting-Started-Objective-C)

* [Video integration](https://github.com/appodeal/appodeal-apple-tv-sdk-demo/wiki/Video-Integration)   

### Advanced usageObjective-C projects
* [User setting] (https://github.com/appodeal/appodeal-apple-tv-sdk-demo/wiki/Setting-user-data)
* [Advanced-features] (https://github.com/appodeal/appodeal-apple-tv-sdk-demo/wiki/Advanced-features)

## Integrating the Appodeal SDK Swift projects

[**Getting Started Swift**](https://github.com/appodeal/appodeal-apple-tv-sdk-demo/wiki/Getting-Started-Swift)
* [Integrating Video Ads](https://github.com/appodeal/appodeal-apple-tv-sdk-demo/wiki/Video-Integration-Swift)

## Demo project Appodeal TVOS SDK
Appodeal provides a sample integration project available on [GitHub]  (https://github.com/appodeal/appodeal-apple-tv-sdk-demo)  

## Preparing Your Apps for TVOS 9 
To avoid a major drop in revenue publishers should turn off App Transport Security until further notice.

To ensure monetisation with some adnetworks in Appodeal is not impacted, publishers should add the following to their plist file to allow any insecure connection:

```
<key>NSAppTransportSecurity</key> 
<dict> 
  <key>NSAllowsArbitraryLoads</key> 
  <true/> 
</dict> 
```

Developers can also edit the plist by adding `NSAppTransportSecurity` key of dictionary type with a dictionary element of `NSAllowsArbitraryLoads` of boolean type set to “Yes”.

![](https://s3.amazonaws.com/appodeal-images/ATS.png)

### Remove warning during compilation
Change Build options:  
**Debug Information Format** *DWARF with dSYM File -> set to DWARF*

## **Updating your IDFA Settings**

when you submit your application to the App you need to update its "Advertising Identifier (IDFA)" settings in order to comply with Apple advertising policy.

On the "Advertising Identifier" section: 
* Turn-on "Yes" on the right pane 
* Opt-in the "Serve advertisements within the app" checkbox 
* Opt-in the confirmation checkbox under "Limit Ad tracking setting in iOS" 
![](https://s3.amazonaws.com/appodeal-images/idfa.png)   