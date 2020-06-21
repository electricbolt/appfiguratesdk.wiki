&nbsp;&nbsp;[Setup](#Setup)   
&nbsp;&nbsp;[Reading current configuration](#reading-current-configuration)   
&nbsp;&nbsp;[Changing and applying configuration](#changing-and-applying-configuration)   

For Appfigurate to be able to configure watchOS apps the following must be observed:

* `APLConfiguration` subclass can optionally be shared between the iOS app and watchOS app.
* When configuring with Appfigurate, the app on the watch **must** be running in the  foreground.
* If your watchOS app uses `WCSessionDelegate`, then you may need to call `APLSessionDidReceiveMessage()` programmatically. See `WCSession` section of [Advanced configuration](Advanced-configuration).

#### Setup

* Assumes you've followed the [prerequisites](Examples#prerequisites) to install example app metadata.
* Select `WatchExample (ObjC watchOS)` or `WatchExample (Swift watchOS)` in Xcode scheme drop down.
* Tap run to install WatchExample onto the Apple Watch, and AppfigurateExample onto the paired iPhone.
* The Apple Watch will display the following:

<img src="Images/WatchStep1.png" width="184" height="224"/>

* The example displays a storyboard of the current configuration.

#### Reading current configuration

* On the paired iPhone, run Appfigurate.
* Note that your app name is currently listed as `example`. The first successful launch of WatchExample will see the app name, version number and icon updated.
* Tap the `example` row. AppfigurateExample will now be launched on the paired iPhone. The iPhone will proxy the configuration request to the Watch.
* The screen will briefly flash and then control will be given back to Appfigurate, at which point the current configuration of WatchExample will be displayed on the screen:

<img src="Images/WatchStep2.png" width="281" height="500"/>

#### Changing and applying configuration

* Change the *boolean* switch to the opposite value.
* Tap the `Apply ⌄` button in navigation bar. The AppfigurateExample app will now be launched on the iPhone. The iPhone will proxy the configuration payload to the Watch.
* The WatchExample will have the configuration payload applied, and the screen will update reflecting the new *boolean* value.
