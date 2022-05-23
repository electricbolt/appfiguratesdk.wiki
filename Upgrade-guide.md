[Upgrading Appfigurate SDK 1.4.0 to 2.2.0](#upgrading-appfigurate-sdk-140-to-220)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Runtime compatibility](#runtime-compatibility)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Source compatibility](#source-compatibility)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Info.plist changes](#infoplist-changes)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Project changes](#project-changes)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Objective-C changes](#objective-c-changes)  
[Upgrading Appfigurate SDK 2.1.1 to 2.2.0](#upgrading-appfigurate-sdk-211-to-220)  
[Upgrading your APLConfiguration subclass from Objective-C ‣ Swift](#upgrading-your-aplconfiguration-subclass-from-objective-c--swift)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Output Swift implementation](#output-swift-implementation)  
    &nbsp;&nbsp;&nbsp;&nbsp;[Macros ‣ Property wrappers](#macros--property-wrappers)  
    &nbsp;&nbsp;&nbsp;&nbsp;[@objcMembers/@objc](#objcmembersobjc)  
[Upgrading Appfigurate SDK 2.2.1 to 3.0.0](#upgrading-appfigurate-sdk-221-to-300)

## Upgrading Appfigurate SDK 1.4.0 to 2.2.0

### Runtime compatibility

Appfigurate app 2.2.0 is backwardly runtime compatible with apps and app extensions linked against Appfigurate library 1.4.0.

### Source compatibility

Appfigurate 2.2.0 is mostly source compatible with 1.4.0. Some minor changes are required:

### Info.plist changes

- Remove the `APLInstallDelegateMethods` key/value pair if it exists. Appfigurate Library no longer supports swizzling `UIApplicationDelegate` or `WKExtensionDelegate`. Instead you must programmatically call [APLApplicationDidFinishLaunchingWithOptions](advanced-configuration#ios-apps), `APLApplicationDidFinishLaunching` and `APLApplicationOpenURL` at the appropriate times.

### Project changes

- Appfigurate Library is now distributed as a single static XCFramework rather than separate `libAppfigurateLibrary.a` (iOS) and `libAppfigurateLibraryWatch.a` (watchOS) static libraries.

- Delete the old `libAppfigurateLibrary.a` and/or `libAppfigurateLibraryWatch.a` files from your project. Remove any search paths that pertain to Appfigurate under the `App target` ‣ `Build Settings` ‣ `Library Search Paths/Header Search Paths`.

- Add `AppfiguateLibrary.xcframework` to your project by dragging the `.xcframework` bundle over the top of the project navigator into your projects `Frameworks` directory. You can also continue to use [Swift Package Manager, Cocoapods or Carthage](integration).

<img src="Images/DragDropXCFramework.png" width="765" height="325"/>

- Appfigurate Library requires Swift to be linked to your target. If your Objective-C project doesn't currently have any Swift source files, you'll need to create at least one empty `.swift` file.

### Objective-C changes

- References to `#import "AppfigurateLibrary.h"` need to be changed to `@import AppfigurateLibrary;`.

- The configuration property macros all contain an extra `restart` parameter. The `restart` parameter is after the `description` parameter in every macro. If your configuration property requires an app restart after changing, set the value to YES.

> SDK 1.4.0 examples (before)

```objc
BOOL_PROPERTY(logging, @"Enable debug logging to console");
DOUBLE_PROPERTY_SLIDER(maxDecibel, 60.5, 120.41, APLIconSliderVolume, @"Clipping - decibels");
STRING_PROPERTY_LIST(backgroundColorHex, @"Color of background", @{@"LightGray":@"#d3d3d3", @"White":@"#ffffff", @"Beige":@"f5fcdc"});
```

> SDK 2.2.0 examples (after)

```objc
BOOL_PROPERTY(logging, @"Enable debug logging to console", NO);
DOUBLE_PROPERTY_SLIDER(maxDecibel, 60.5, 120.41, APLIconSliderVolume, @"Clipping - decibels", NO);
STRING_PROPERTY_LIST(backgroundColorHex, @"Color of background", NO, @{@"LightGray":@"#d3d3d3", @"White":@"#ffffff", @"Beige":@"f5fcdc"});
```

- Add an implementation of the C `APLConfigurationClass` function (prototype available in `Appfigurate.h` header) to the bottom of your `APLConfiguration` subclass:

```objc
...
   self.debugLogging = YES;
   self.serverURL = @"https://www.yourappserver.com/api";
}

@end

Class APLConfigurationClass(void) {
    return [ExampleConfiguration class];
}
```

## Upgrading Appfigurate SDK 2.1.1 to 2.2.0

### Runtime compatibility

Appfigurate app 2.2.0 is backwardly runtime compatible with apps and app extensions linked against Appfigurate library 2.1.1.

### Source compatibility

Appfigurate 2.2.0 is mostly source compatible with 2.1.1. Some minor changes are required:

### Info.plist changes

- Remove the `APLConfigurationClass` key/value pair. In order to improve reliability and startup time of your app, Appfigurate Library no longer uses the `APLConfigurationClass` key/value pair to instantiate your `APLConfiguration` subclass. Instead it calls the `APLConfigurationClass` function that you implement (see Objective-C/Swift changes below):

### Objective-C/Swift changes

- Add a new C function `APLConfigurationClass` to the bottom of your APLConfiguration subclass:

> Objective-C example

```objective-c
Class APLConfigurationClass(void) {
    return [ExampleConfiguration class];
}
```

> Swift example

```swift
@_cdecl("APLConfigurationClass")
func APLConfigurationClass() -> AnyClass {
    return ExampleConfiguration.self
}
```

## Upgrading your APLConfiguration subclass from Objective-C ‣ Swift

One of the key features of Appfigurate 2.2.0 is support for Swift 5.3 using property wrappers. It is relatively simple to upgrade your `APLConfiguration` subclass from Objective-C to Swift:

### Output Swift implementation

Using Appfigurate tap ≡ ‣ *App* ‣ Output Implementation under the SWIFT LIBRARY INTEGRATION section. The output will be similar to the following:

```swift

import Foundation
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

	@BoolProperty(description: "Log debug output to console", restart: false)
	var debugLogging: Bool

	@StringPropertyListEdit(regex: #"https://[\w\.-]+\.yourappserver.com/.*"#, description: "Application server url", restart: false, values: ["Dev":"https://dev.yourappserver.com/api", "Prod":"https://www.yourappserver.com/api"])
	var serverURL: String

	override func allowInvalidSignatures() -> Bool {
		return !ENCRYPTED()
	}

	override func publicKey() -> String {
		// 41 36 87 71 0D 05
		return "-----BEGIN PUBLIC KEY-----\n" +
			"MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA4TZnKfGeXttN7Rr3eiAZ\n" +
			"PMEPsZvbo7lgIpMh6OjgBsoqkJJP0yXXLtpqsBCv8vm7RYqCn5+yfkiCQiXvkJBz\n" +
			"FSKmLF9EPR9l1H+32Id82dDuseD70D66puPUHjciEgmU18DpW2NVvTAykMwTEsiR\n" +
			"0h/ExBEhUe75qtwlVno8cMFbEfVtiGbKECvWIr122ED71T0Jt2Bcxqx1a7c1hPIV\n" +
			"RwLxIfWfE0+2rB9nJVPBgsTVPywibDvjio82FousyMDmvkAbMq5iyuyvJ0+5bATz\n" +
			"o12GEt5lSiQlCMzfmkWYBROMDCh27qGFVVo1XAUCVsMfsW9n4iQcoLAdUp/LI3B3\n" +
			"ywIDAQAB\n" +
			"-----END PUBLIC KEY-----\n"
	}

	override func reset() {
		debugLogging = true
		serverURL = "https://www.yourappserver.com/api"
	}

}

@_cdecl("APLConfigurationClass")
func APLConfigurationClass() -> AnyClass {
    return ExampleConfiguration.self
}
```

Delete the `debugLogging` and `serverURL` properties and port your Objective-C properties across one-by-one as per the following [Macros ‣ Property wrappers](Upgrade-guide#macros--property-wrappers) section below.

### Macros ‣ Property wrappers

Appfigurate's swift property wrappers are named the same as the Objective-C macros making it easy to port:

Objective-C macro | Swift property wrapper
--- | ---
[BOOL_PROPERTY](Subclassing-APLConfiguration-BOOL#objective-c-bool-switch-implementation) | [@BoolProperty](Subclassing-APLConfiguration-BOOL#swift-bool-switch-implementation)
[STRING_PROPERTY_EDIT](Subclassing-APLConfiguration-plain-NSString#objective-c-nsstring-editable-implementation) | [@StringPropertyEdit](Subclassing-APLConfiguration-plain-NSString#swift-string-editable-implementation)
[STRING_PROPERTY_LIST](Subclassing-APLConfiguration-plain-NSString#objective-c-nsstring-list-implementation) | [@StringPropertyList](Subclassing-APLConfiguration-plain-NSString#swift-string-list-implementation)
[STRING_PROPERTY_LIST_EDIT](Subclassing-APLConfiguration-plain-NSString#objective-c-nsstring-editable-list-implementation) | [@StringPropertyListEdit](Subclassing-APLConfiguration-plain-NSString#swift-string-editable-list-implementation)
[ENCRYPTED_STRING_PROPERTY_LIST_EDIT](Subclassing-APLConfiguration-encrypted-NSString#objective-c-nsstring-editable-list-implementation) | [@EncryptedStringPropertyListEdit](Subclassing-APLConfiguration-encrypted-NSString#swift-string-editable-list-implementation)
[INT_PROPERTY_SLIDER](Subclassing-APLConfiguration-NSInteger#objective-c-nsinteger-slider-implementation) | [@IntPropertySlider](Subclassing-APLConfiguration-NSInteger#swift-int-slider-implementation)
[INT_PROPERTY_EDIT](Subclassing-APLConfiguration-NSInteger#objective-c-nsinteger-editable-implementation) | [@IntPropertyEdit](Subclassing-APLConfiguration-NSInteger#swift-int-editable-implementation)
[INT_PROPERTY_LIST](Subclassing-APLConfiguration-NSInteger#objective-c-nsinteger-list-implementation) | [@IntPropertyList](Subclassing-APLConfiguration-NSInteger#swift-int-list-implementation)
[INT_PROPERTY_LIST_EDIT](Subclassing-APLConfiguration-NSInteger#objective-c-nsinteger-editable-list-implementation) | [@IntPropertyListEdit](Subclassing-APLConfiguration-NSInteger#swift-int-editable-list-implementation)
[FLOAT_PROPERTY_SLIDER](Subclassing-APLConfiguration-float#objective-c-Float-slider-implementation) | [@FloatPropertySlider](Subclassing-APLConfiguration-float#swift-float-slider-implementation)
[FLOAT_PROPERTY_EDIT](Subclassing-APLConfiguration-float#objective-c-Float-editable-implementation) | [@FloatPropertyEdit](Subclassing-APLConfiguration-float#swift-float-editable-implementation)
[FLOAT_PROPERTY_LIST](Subclassing-APLConfiguration-float#objective-c-Float-list-implementation) | [@FloatPropertyList](Subclassing-APLConfiguration-float#swift-float-list-implementation)
[FLOAT_PROPERTY_LIST_EDIT](Subclassing-APLConfiguration-float#objective-c-Float-editable-list-implementation) | [@FloatPropertyListEdit](Subclassing-APLConfiguration-float#swift-float-editable-list-implementation)
[DOUBLE_PROPERTY_SLIDER](Subclassing-APLConfiguration-double#objective-c-double-slider-implementation) | [@DoublePropertySlider](Subclassing-APLConfiguration-double#swift-double-slider-implementation)
[DOUBLE_PROPERTY_EDIT](Subclassing-APLConfiguration-double#objective-c-double-editable-implementation) | [@DoublePropertyEdit](Subclassing-APLConfiguration-double#swift-double-editable-implementation)
[DOUBLE_PROPERTY_LIST](Subclassing-APLConfiguration-double#objective-c-double-list-implementation) | [@DoublePropertyList](Subclassing-APLConfiguration-double#swift-double-list-implementation)
[DOUBLE_PROPERTY_LIST_EDIT](Subclassing-APLConfiguration-double#objective-c-double-editable-list-implementation) | [@DoublePropertyListEdit](Subclassing-APLConfiguration-double#swift-double-editable-list-implementation)
[ACTION_METHOD](Subclassing-APLConfiguration-actions#objective-c-action_method-implementation) | [No Swift equivalent](Subclassing-APLConfiguration-actions#swift-implementation)

> Objective-C Example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) BOOL logging;
@end

@implementation Configuration
BOOL_PROPERTY(logging, @"Enable debug logging to console", NO);
...
```

> Swift Example

```swift
@objcMembers class Configuration: APLConfiguration {
    @BoolProperty(description: "Enable debug logging to console", restart: false)
    var logging: Bool
    ...
```

### @objcMembers/@objc

You must either mark the entire `APLConfiguration` subclass with `@objcMembers` (recommended approach) or mark each configuration property individually with `@objc`. Omitting these markers will cause the properties to be unavailable for access by Appfigurate Library.

> @objcMembers Example

```swift
@objcMembers class Configuration: APLConfiguration {
    @BoolProperty(description: "Enable debug logging to console", restart: false)
    var logging: Bool
    ...
```

>@objc Example

```swift
class Configuration: APLConfiguration {
    @BoolProperty(description: "Enable debug logging to console", restart: false)
    @objc var logging: Bool
    ...
```

## Upgrading Appfigurate SDK 2.2.1 to 3.0.0

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in private beta test. SDK and Documentation is  subject to change.

### Runtime compatibility

Appfigurate app 3.0.0 is backwardly runtime compatible with apps and app extensions linked against Appfigurate library 2.2.1.

### Source compatibility

Appfigurate 3.0.0 is mostly source compatible with 2.2.1. Some minor changes are required:

- The `[APLConfiguration customIdentifier]` method is no longer supported and you should remove any subclass implementations.
