# Appodeal TVOS SDK
![](https://img.shields.io/badge/version-v1.0.0-brightgreen.svg) [![](https://img.shields.io/badge/download-here-red.svg)](https://bit.ly/1UdEyk1)  
The Appodeal TVOS SDK is a mediation network. It
provides the functionality for showing video ads.

Requirements
------------
* Xcode 7.3  
* Deployment target of TVOS 9.0 or higher

Adding the SDK to your Xcode project
------------  

## Manually, using the SDK download

### Download SDK

1. Download the [latest TVOS SDK version](https://bit.ly/1UdEyk1) and extract Appodeal TVOS SDK.
2. Open your project in Xcode, then drag and drop **Appodeal.framework** and **Resources** folder onto your project or workspace (use the "Product Navigator view") and choose "Copy items into destination group's folder and click Finish".  

![](http://dl.dropbox.com/s/8z80aridd4gqxub/Screen%20Shot%202015-04-23%20at%204.30.58%20PM.png)

### Add other frameworks that the SDK requires

Appodeal TVOS SDK works on >= TVOS 9.0 version and is compatible with both ARC and non-ARC projects. It depends (Project Settings -> Build Phases -> Link Binary With Libraries) on the following Apple frameworks:

* AdSupport
* AudioToolbox
* AVFoundation
* CFNetwork
* CoreFoundation
* CoreGraphics
* CoreImage
* CoreLocation
* CoreMedia
* CoreMotion
* CoreTelephony
* EventKit
* EventKitUI
* JavaScriptCore
* libc++
* libsqlite3.dylib
* libxml2.2.dylib
* libz.dylib
* MediaPlayer
* MessageUI
* MobileCoreServices
* QuartzCore
* SafariServices   
* Security
* Social
* StoreKit
* SystemConfiguration
* Twitter
* UIKit
* WebKit
* CoreBluetooth

You will need the latest developer tools in order to build Appodeal TVOS SDK. Old Xcode versions might work, but compatibility will not be explicitly maintained.

3. Linker Flags: Click Project -> Build Settings -> Search for other linker flags -> Add "-ObjC"

![](http://dl.dropbox.com/s/bqlv32995a4t164/Screen%20Shot%202015-04-23%20at%204.38.45%20PM.png)

## For Applications that use MRC

If your application uses Manual Reference Counting (MRC) you must tell the compiler to build the MoPub iOS SDK source files with ARC. This has no impact on your application and can be done relatively easily:

First, click on your application's target, then click on Build Phases and expand the Compile Sources group. Now select all the MoPubSDK source files. These will be grouped together near the end if you have recently dragged the SDK in.

Once the files are selected scroll down and double click on the last file. You should see a blank popup appear. Enter `-fobjc-arc` and hit return. This should add the `-fobjc-arc` flag to all the selected files.


## SDK Initialization

In `AppDelegate.swift` start sdk initialization with one of these methods:
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY")` - initialized video
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", autocache: (BOOL)autocache)`
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", types: (AppodealAdType)types)`
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", types: (AppodealAdType)types, autocache: (BOOL)autocache)`

in `didFinishLaunchingWithOptions` method
>types set Ad types (ex. `AppodealAdType.RewardedVideo`, `AppodealAdType.Video`)  
    ALL and ANY - combination of all currently supported and future ad types
    To combine Ad types use following example: `let adTypes: AppodealAdType = [.Interstitial, .Banner];           Appodeal.initializeWithApiKey("YOUR_API_KEY", types: adTypes)`



```swift

import UIKit
import Appodeal

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
        Appodeal.initializeWithApiKey("APPODEAL_APP_KEY")
        return true
    }

}

@end
```