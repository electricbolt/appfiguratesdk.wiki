&nbsp;&nbsp;[Setup](#Setup)   
&nbsp;&nbsp;[Changing and applying configuration](#changing-and-applying-configuration)  

For Appfigurate to be able to configure app extensions the following must be observed:

* `APLConfiguration` subclass must be shared between watchOS app extension and watchOS intent extension.
* Since the configuration is stored in the keychain, the keychain must be shared between the watchOS app extension and intent extension

For more information on keychain sharing and associated `Info.plist` attributes, see [Advanced configuration](Advanced-configuration).

#### Setup

* Assumes you've followed the [prerequisites](Examples#prerequisites) to install example app metadata.
* Select `WatchExample (ObjC watchOS)` or `WatchExample (Swift watchOS)` in Xcode scheme drop down.
* Tap run to install WatchExample onto the Apple Watch, and AppfigurateExample onto the paired iPhone.
* Once WatchExample is running, long press the digital crown to invoke Siri.

<img src="Images/WatchIntent0.png" width="325" height="299"/>

Siri will be invoked:

<img src="Images/WatchIntent1.png" width="184" height="224"/>

Speak the following "send message using watch example".

<img src="Images/WatchIntent2.png" width="184" height="224"/>

If Siri responds with "unknown app watch example", then you should try again. Siri can take several minutes to recognise a new intent. See Xcode documentation [Test Your Intents App Extension](https://developer.apple.com/documentation/sirikit/creating_an_intents_app_extension) for more details.

Speak the following "bob".

In the console, you will see `NSLog` output, showing the current configuration of `boolean` property in the `ExampleConfiguration` class.

<img src="Images/Console0.png" width="640" height="250"/>

#### Changing and applying configuration

Using Appfigurate on the paired iPhone, change the `boolean` property to the opposite value and click `Apply`. Speak again to Siri, and notice that the `NSLog` output in console has now changed.