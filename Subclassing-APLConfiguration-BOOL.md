&nbsp;&nbsp;[Objective-C BOOL switch implementation](#objective-c-bool-switch-implementation)   

&nbsp;&nbsp;[Swift Bool switch implementation](#swift-bool-switch-implementation)   

&nbsp;&nbsp;[Java boolean switch implementation](#java-boolean-switch-implementation)    

&nbsp;&nbsp;[Kotlin Boolean switch implementation](#kotlin-boolean-switch-implementation)    

&nbsp;&nbsp;[Dart bool implementation](#dart-bool-implementation)    

## Objective-C (iOS, watchOS)

`BOOL` properties must be either `YES` or `NO`. The default value of a `BOOL` property is `NO`. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Objective-C BOOL switch interface

`BOOL` properties should be declared in your `APLConfiguration` subclass header file as follows:

```objc
@property(assign) BOOL propertyName;
```

#### Objective-C BOOL switch implementation

```objc
BOOL_PROPERTY(propertyName, description, restart)
```

Allows the `BOOL` property to be changed in Appfigurate using a switch. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, assign) BOOL logging;

@end

@implementation Configuration

BOOL_PROPERTY(logging, @"Enable debug logging to console", NO);
...
```

> Appfigurate UI element example

<img src="Images/UISwitch.png" width="375" height="72"/>

## Swift (iOS, watchOS)

`Bool` properties must be either `true` or `false`. The default value of a `Bool` property is `false`. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Swift Bool switch implementation

```swift
@BoolProperty(description, restart)
var propertyName: Bool
```

Allows the `Bool` property to be changed in Appfigurate using a switch. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift

import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @BoolProperty(description: "Enable debug logging to console", restart: false)
    var logging: Bool
    ...
```

> Appfigurate UI element example

<img src="Images/UISwitch.png" width="375" height="72"/>

## Java (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

`boolean` properties must be either `true` or `false`. The default value of a `boolean` property is `false`. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Java boolean switch implementation

```java
@BooleanProperty(description, restart)
public boolean propertyName;
```

Allows the `boolean` property to be changed in Appfigurate using a switch. If `restart` is `true`, then the app will be restarted if the property value changes.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.BooleanProperty;

public class AppConfiguration extends Configuration {

    @BooleanProperty(description = "Enable debug logging to console", restart = false)
    public boolean logging;
    ...
```

> Appfigurate UI element example

<img src="Images/UISwitch.png" width="375" height="72"/>

## Kotlin (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

`Boolean` properties must be either `true` or `false`. The default value of a `Boolean` property is `false`. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Kotlin Boolean switch implementation

```kotlin
@BooleanProperty(description, restart)
var propertyName = false
```

Allows the `Boolean` property to be changed in Appfigurate using a switch. If `restart` is `true`, then the app will be restarted if the property value changes.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.BooleanProperty

public class AppConfiguration : Configuration() {

    @BooleanProperty(description = "Enable debug logging to console", restart = false)
    var logging = false
    ...
```

> Appfigurate UI element example

<img src="Images/UISwitch.png" width="375" height="72"/>

## Dart (Flutter for iOS, Flutter for Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The flutter `APLNativeConfiguration` class defers to the underlying platform `APLConfiguration` (iOS) or `nz.co.electricbolt.appfiguratelibrary.Configuration` (Android) subclass to read property values.

#### Dart bool implementation

```dart
bool get propertyName => nativeBool('propertyName');
```

> Dart example

```dart
import 'package:appfiguratelibrary/appfiguratelibrary.dart';

public class Configuration extends APLNativeConfiguration {

    bool get logging => nativeBool('logging');
    ...
```