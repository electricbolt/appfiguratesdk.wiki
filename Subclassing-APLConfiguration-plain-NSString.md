&nbsp;&nbsp;[Objective-C NSString editable implementation](#objective-c-nsstring-editable-implementation)   
&nbsp;&nbsp;[Objective-C NSString list implementation](#objective-c-nsstring-list-implementation)   
&nbsp;&nbsp;[Objective-C NSString editable list implementation](#objective-c-nsstring-editable-list-implementation)   

&nbsp;&nbsp;[Swift String editable implementation](#swift-string-editable-implementation)   
&nbsp;&nbsp;[Swift String list implementation](#swift-string-list-implementation)   
&nbsp;&nbsp;[Swift String editable list implementation](#swift-string-editable-list-implementation)  

&nbsp;&nbsp;[Java String editable implementation](#java-string-editable-implementation)   
&nbsp;&nbsp;[Java String list implementation](#java-string-list-implementation)   
&nbsp;&nbsp;[Java String editable list implementation](#java-string-editable-list-implementation)  

&nbsp;&nbsp;[Kotlin String editable implementation](#kotlin-string-editable-implementation)   
&nbsp;&nbsp;[Kotlin String list implementation](#kotlin-string-list-implementation)   
&nbsp;&nbsp;[Kotlin String editable list implementation](#kotlin-string-editable-list-implementation)  

&nbsp;&nbsp;[Dart implementation](#dart-implementation)   

## Objective-C (iOS, watchOS)

The default value of a `NSString` is nil. You can change the default value of the property by assigning a new value in an overridden `reset` method.

`@property(strong) NSString* propertyName;`

This page describes plain textual strings. Appfigurate also supports [encrypted strings](./Subclassing-APLConfiguration-encrypted-NSString).

#### Objective-C NSString editable implementation

`STRING_PROPERTY_EDIT(propertyName, regex, description, restart)`

The `NSString` property can be changed in Appfigurate using a text field with an optional regular expression validating input.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, strong) NSString* usernameOverride;

@end

@implementation Configuration

STRING_PROPERTY_EDIT(usernameOverride, @"", @"Overridden session username", NO);
...
```

> Appfigurate UI element example

<img src="Images/StringEdit.png" width="375" height="74"/>

#### Objective-C NSString list implementation

`STRING_PROPERTY_LIST(propertyName, description, restart, ...)`

The `NSString` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, strong) NSString* backgroundColorHex;

@end

@implementation Configuration

STRING_PROPERTY_LIST(backgroundColorHex, @"Color of background", NO, @{@"LightGray": @"#d3d3d3", @"White": @"#ffffff", @"Beige": @"f5fcdc"});
...
```

> Appfigurate UI element example

<img src="Images/StringList.png" width="375" height="72"/>

#### Objective-C NSString editable list implementation

`STRING_PROPERTY_LIST_EDIT(propertyName, regex, description, restart, ...)`

The `NSString` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and an optional regular expression validating input.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, strong) NSString* foregroundColorHex;

@end

@implementation Configuration

STRING_PROPERTY_LIST_EDIT(foregroundColorHex, @"^#([a-f0-9]{6})$", @"Color of foreground", NO, @{@"Black": @"#000000", @"MistyRose": @"#ffe4e1", @"LightBlue": @"add8e6"});
...
```

> Appfigurate UI element example

<img src="Images/StringListEdit.png" width="375" height="72"/>

## Swift (iOS, watchOS)

The default value of a `String` is nil. You can change the default value of the property by assigning a new value in an overridden `reset` method.

This page describes plain textual strings. Appfigurate also supports [encrypted strings](./Subclassing-APLConfiguration-encrypted-NSString).

#### Swift String editable implementation

```swift
@StringPropertyEdit(regex, description, restart)
var propertyName: String
```

The `String` property can be changed in Appfigurate using a text field with an optional regular expression validating input.

> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @StringPropertyEdit(regex: "", description: "Overridden session username", restart: false)
    var usernameOverride: String
    ...
```

> Appfigurate UI element example

<img src="Images/StringEdit.png" width="375" height="74"/>

#### Swift String list implementation

```swift
@StringPropertyList(description, restart, values)
var propertyName: String
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices.

> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @StringPropertyList(description: "Color of background", restart: false, values: ["LightGray":"#d3d3d3", "White":"#ffffff", "Beige":"f5fcdc"])
    var backgroundColorHex: String
    ...
```

> Appfigurate UI element example

<img src="Images/StringList.png" width="375" height="72"/>

#### Swift String editable list implementation

```swift
@StringPropertyListEdit(regex, description, restart, values)
var propertyName: String
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and an optional regular expression validating input.

> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @StringPropertyListEdit(regex: "^#([a-f0-9]{6})$", description: "Color of foreground", restart: false, values: ["Black":"#000000", "MistyRose":"#ffe4e1", "LightBlue":"add8e6"])
    var foregroundColorHex: String
    ...
```

> Appfigurate UI element example

<img src="Images/StringListEdit.png" width="375" height="72"/>

## Java (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The default value of a `String` is null. You can change the default value of the property by assigning a new value in an overridden `reset` method.

This page describes plain textual strings. Appfigurate also supports [encrypted strings](./Subclassing-APLConfiguration-encrypted-NSString).

#### Java String editable implementation

```java
@StringPropertyEdit(description, regularExpression, restart)
String propertyName;
```

The `String` property can be changed in Appfigurate using a text field with an optional regular expression validating input.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.StringPropertyEdit;

public class AppConfiguration extends Configuration {

    @StringPropertyEdit(description = "Overridden session username", regularExpression = "", restart = false)
    public String usernameOverride;
    ...
```

> Appfigurate UI element example

<img src="Images/StringEdit.png" width="375" height="74"/>

#### Java String list implementation

```java
@StringPropertyList(description, keys, values, restart)
String propertyName;
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.StringPropertyList;

public class AppConfiguration extends Configuration {

    @StringPropertyList(description = "Color of background", keys = {"LightGray", "White", "Beige"}, values = {"#d3d3d3", "#ffffff", "f5fcdc"}, restart = false) 
    public String backgroundColorHex;
    ...
```

> Appfigurate UI element example

<img src="Images/StringList.png" width="375" height="72"/>

#### Java String editable list implementation

```java
@StringPropertyListEdit(description, regularExpression, keys, values, restart)
String propertyName;
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and an optional regular expression validating input.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.StringPropertyListEdit;

public class AppConfiguration extends Configuration {

    @StringPropertyListEdit(description = "Color of foreground", regularExpression = "^#([a-f0-9]{6})$", keys = {"Black", "MistyRose", "LightBlue"}, values = {"#000000", "#ffe4e1", "add8e6"}, restart = false)
    public String foregroundColorHex;
    ...
```

> Appfigurate UI element example

<img src="Images/StringListEdit.png" width="375" height="72"/>

## Kotlin (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The default value of a `String` is null. You can change the default value of the property by assigning a new value in an overridden `reset` method.

This page describes plain textual strings. Appfigurate also supports [encrypted strings](./Subclassing-APLConfiguration-encrypted-NSString).

#### Kotlin String editable implementation

```kotlin
@StringPropertyEdit(description, regularExpression, restart)
var propertyName: String? = null
```

The `String` property can be changed in Appfigurate using a text field with an optional regular expression validating input.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.StringPropertyEdit

class AppConfiguration : Configuration() {

    @StringPropertyEdit(description = "Overridden session username", regularExpression = "", restart = false)
    var usernameOverride: String? = null
    ...
```

> Appfigurate UI element example

<img src="Images/StringEdit.png" width="375" height="74"/>

#### Kotlin String list implementation

```kotlin
@StringPropertyList(description, keys, values, restart)
var propertyName: String? = null
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.StringPropertyList

class AppConfiguration : Configuration() {

    @StringPropertyList(description = "Color of background", keys = ["LightGray", "White", "Beige"], values = ["#d3d3d3", "#ffffff", "f5fcdc"], restart = false) 
    var backgroundColorHex: String? = null
    ...
```

> Appfigurate UI element example

<img src="Images/StringList.png" width="375" height="72"/>

#### Kotlin String editable list implementation

```kotlin
@StringPropertyListEdit(description, regularExpression, keys, values, restart)
var propertyName: String? = null
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and an optional regular expression validating input.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.StringPropertyListEdit

class AppConfiguration : Configuration() {

    @StringPropertyListEdit(description = "Color of foreground", regularExpression = "^#([a-f0-9]{6})$", keys = ["Black", "MistyRose", "LightBlue"], values = ["#000000", "#ffe4e1", "add8e6"], restart = false)
    var foregroundColorHex: String? = null
    ...
```

> Appfigurate UI element example

<img src="Images/StringListEdit.png" width="375" height="72"/>

## Dart (Flutter for iOS, Flutter for Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The flutter `APLNativeConfiguration` class defers to the underlying platform `APLConfiguration` (iOS) or `nz.co.electricbolt.appfiguratelibrary.Configuration` (Android) subclass to read property values.

The underlying platform property value can either be a plain textual string or an [encrypted string](./Subclassing-APLConfiguration-encrypted-NSString).

#### Dart implementation

```dart
String get propertyName => nativeString('propertyName');
```

> Dart example

```dart
import 'package:appfiguratelibrary/appfiguratelibrary.dart';

public class Configuration extends APLNativeConfiguration {

    String get foregroundColorHex => nativeString('foregroundColorHex');
    ...
```