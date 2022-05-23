> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in private beta test. Any documentation referencing version 3 is subject to change.

Appfigurate provides the ability to change configuration properties in iOS and watchOS, apps and app extensions, securely, at runtime.

* Do your Xcode projects suffer from slow compilation and deployment times? Speed up development and testing by removing the edit/compile/deploy cycle, when you just need to change your apps configuration properties.
* Multiple test environments? Reduce your Xcode projects complexity by removing custom build schemes. Build, deploy and test just one app across multiple test regions.

Appfigurate SDK consists of:

* Appfigurate app, both an iOS Simulator and [App Store](https://itunes.apple.com/us/app/appfigurate/id1332575368?ls=1&mt=8) build - to allow you to configure your apps configuration properties at runtime.
* [Source editor extension for Xcode](AppfigurateSE-(String-Encryption-utility)) (available on the [Mac App Store](https://apps.apple.com/us/app/appfiguratese/id1466929147?ls=1&mt=12)) to automate the encryption of strings.
* Appfigurate library static XCFramework to link into your iOS and watchOS app and app extensions.
* Guides & API docs.
* Comprehensive set of example apps demonstrating the integration of Appfigurate library.

### iPhone

<img src="Images/LetterLearner_iPhone.png" width="640" height="558"/>

### iPad split view

<img src="Images/LetterLearner_iPad.png" width="640" height="480"/>

## Features

Feature                                 | Appfigurate Simulator | Appfigurate App Store
--------------------------------------- | --------------------- | ---------------------
Compatible with Xcode 12.4+, Xcode 13 | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
Support for Apple Silicon Macs | <img src="Images/greentick.png" width="20" height="20"/> | 
[Configure iOS 10.0+ apps](AppfigurateExample) | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
[Configure iOS 10.0+ app extensions](ActionExample-Extension) | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
[Configure watchOS 3.0+ app extensions](WatchExample) | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
[Configure watchOS 3.2+ app intent extensions](WatchExample-Intent-Extension) | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
[Configure iOS UI automation tests](Automation-testing) | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
Supports iOS 13 dark mode & iPad split view | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
Execute custom action methods locally | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
Apply configuration locally | <img src="Images/greentick.png" width="20" height="20"/> | <img src="Images/greentick.png" width="20" height="20"/>
Apply configuration remotely (via SMS/Email) |  | <img src="Images/greentick.png" width="20" height="20"/>
Your apps metadata shared across all Simulators | <img src="Images/greentick.png" width="20" height="20"/> |
Your apps metadata securely stored on each Device |  | <img src="Images/greentick.png" width="20" height="20"/>
Unlock Appfigurate with PIN/TouchID/FaceID |   | <img src="Images/greentick.png" width="20" height="20"/>

## Download the SDK

Clone the Appfigurate repository using the terminal command:

```bash
git clone https://github.com/electricbolt/appfiguratesdk.git
```

### Simulator build
To install the Appfigurate Simulator app into your iOS Simulator, open `AppfigurateWorkspace.xcworkspace` in Xcode 12.4 or above, ensure `Appfigurate` is selected in the Scheme popup, choose your Simulator device e.g. `iPhone SE (2nd generation)` and run.

<img src="Images/AppfigurateScheme.png" width="272" height="24"/>

### Device build
The Appfigurate Simulator app cannot be installed onto a real device, you must install the [App Store](https://itunes.apple.com/us/app/appfigurate/id1332575368?ls=1&mt=8) build instead.

## Integrate Appfigurate Library

Learn how to [integrate](integration) Appfigurate Library into your app using Swift Package Manager, CocoaPods, Carthage or manually using Objective-C or Swift.

## Guides

[Upgrading from 1.4.0 to 2.2.0](Upgrade-guide)

[API docs](https://www.electricbolt.co.nz/api/) for both Objective-C & Swift.

[Examples](Examples) apps included in SDK.

[Subclassing APLConfiguration](Subclassing-APLConfiguration) to implement your configuration properties.

Best practice, [security and export compliance](Security-and-export-compliance).

[Advanced configuration](Advanced-configuration) - Info.plist options and app startup requirements.

Listening for configuration changes and [additional library functions](Additional-functions).

[Displaying overridden configuration](Displaying_overridden_configuration) in your iOS app.

Using Appfigurate to simplify your [XCUITest automation testing](Automation-testing).

[Release history](https://github.com/electricbolt/appfiguratesdk/blob/master/VERSIONS.md).