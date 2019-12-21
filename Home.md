Appfigurate™ is a suite of tools for iOS and watchOS developers and testers, that allow you to securely configure your apps and app extensions at runtime. Appfigurate increases your efficiency by removing the edit/compile/deploy cycle when you need to make configuration changes. Appfigurate consists of:

* Appfigurate app - both an iOS Simulator and an [App Store](https://itunes.apple.com/us/app/appfigurate/id1332575368?ls=1&mt=8) build - to allow you to configure your apps at runtime
* AppfigurateSE - a macOS [String Encryption utility](AppfigurateSE-(String-Encryption-utility)) and source editor extension for Xcode (available on the [Mac App Store](https://apps.apple.com/us/app/appfiguratese/id1466929147?ls=1&mt=12))
* Appfigurate library - a tiny static library to embed into your apps
* Examples
* Documentation

### iPhone

![iPhone](Images/LetterLearner_iPhone.png)

### iPad split view

![iPad multitasking](Images/LetterLearner_iPad.png)

## Features

Feature                                 | Appfigurate Simulator | Appfigurate App Store
--------------------------------------- | --------------------- | ---------------------
Compatible with Xcode 10.3, Xcode 11.0+ | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Configure iOS 8.0+ apps | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Configure iOS 8.0+ app extensions | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Configure watchOS 2.0+ app extensions | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Configure watchOS 3.0+ app intent extensions | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Configure iOS UI automation tests | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Supports iOS 13 dark mode & iPad split view | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Execute custom action methods locally | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Apply configuration locally | ![Tick](Images/greentick.png) | ![Tick](Images/greentick.png)
Apply configuration remotely (via SMS/Email) |  | ![Tick](Images/greentick.png)
Your apps metadata shared across all Simulators | ![Tick](Images/greentick.png) |
Your apps metadata securely stored on each Device |  | ![Tick](Images/greentick.png)
Unlock Appfigurate with PIN/TouchID/FaceID |   | ![Tick](Images/greentick.png)
Share metadata with your development team | Console, Clipboard, Mail, Message, Document Picker, Mac Finder (Simulator only), QR code, Multipeer connectivity (Wi-Fi/Bluetooth), AirDrop

## Installing Appfigurate app

Clone the Appfigurate repository using the terminal command:

>git clone https://github.com/electricbolt/appfiguratesdk.git

### Simulator build
To install the Appfigurate Simulator app into your iOS Simulator, open `AppfigurateWorkspace.xcworkspace` in Xcode 10.3 or above, ensure `Appfigurate` is selected in the Scheme popup, choose your Simulator device e.g. `iPhone SE` and run.

![AppfigurateScheme](Images/AppfigurateScheme.png)

### Device build
The Appfigurate Simulator app in this repository cannot be installed onto iOS devices. You should install the iOS device build from the [App Store](https://itunes.apple.com/us/app/appfigurate/id1332575368?ls=1&mt=8) instead.

## Integrate Appfigurate library

Use the following Quick Start Guides to integrate the Appfigurate Library into your app using [CocoaPods](CocoaPods-integration), [Carthage](Carthage-integration) or [manually](Manual-integration).

## Further documentation

[API docs](https://www.electricbolt.co.nz/api/) - Objective-C & Swift.

[Examples](Examples) - examples included in SDK.

[Subclassing APLConfiguration](Subclassing-APLConfiguration) - methods to override in your APLConfiguration subclass.

[Security and export compliance](Security-and-export-compliance) - best practices.

[Advanced configuration](Advanced-configuration) - Info.plist options and app startup.

[Additional library functions](Additional-functions) - listening for configuration changes.

[Displaying overridden configuration](Displaying_overridden_configuration) - in your iOS app.

[XCUITest automation testing](Automation-testing) - using Appfigurate to simplify your automation testing.
