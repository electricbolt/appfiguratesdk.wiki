&nbsp;&nbsp;[Objective-C float slider implementation](#objective-c-Float-slider-implementation)   
&nbsp;&nbsp;[Objective-C float editable implementation](#objective-c-Float-editable-implementation)   
&nbsp;&nbsp;[Objective-C float list implementation](#objective-c-Float-list-implementation)   
&nbsp;&nbsp;[Objective-C float editable list implementation](#objective-c-Float-editable-list-implementation)   

&nbsp;&nbsp;[Swift Float slider implementation](#swift-float-slider-implementation)   
&nbsp;&nbsp;[Swift Float editable implementation](#swift-float-editable-implementation)   
&nbsp;&nbsp;[Swift Float list implementation](#swift-float-list-implementation)   
&nbsp;&nbsp;[Swift Float editable list implementation](#swift-float-editable-list-implementation)   

&nbsp;&nbsp;[Java float slider implementation](#java-float-slider-implementation)   
&nbsp;&nbsp;[Java float editable implementation](#java-float-editable-implementation)   
&nbsp;&nbsp;[Java float list implementation](#java-float-list-implementation)   
&nbsp;&nbsp;[Java float editable list implementation](#java-float-editable-list-implementation)   

&nbsp;&nbsp;[Kotlin Float slider implementation](#kotlin-float-slider-implementation)   
&nbsp;&nbsp;[Kotlin Float editable implementation](#kotlin-float-editable-implementation)   
&nbsp;&nbsp;[Kotlin Float list implementation](#kotlin-float-list-implementation)   
&nbsp;&nbsp;[Kotlin Float editable list implementation](#kotlin-float-editable-list-implementation)   

&nbsp;&nbsp;[Dart implementation](#dart-implementation)   

## Objective-C (iOS, watchOS)

`float` is a single-precision 4 byte floating-point type with an approximate range of 1.2E-38 to 3.4E+38. 

The default value of a `float` is 0.0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

```objc
@property(assign) float propertyName;
```

#### Objective-C float slider implementation

`FLOAT_PROPERTY_SLIDER(propertyName, minValue, maxValue, icon, description, restart)`

The `float` property can be changed in Appfigurate using a slider between minimum and maximum values. You can customize the minimum and maximum images using the `icon` parameter. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, assign) float maxDecibel;

@end

@implementation Configuration

FLOAT_PROPERTY_SLIDER(maxDecibel, 60.5, 120.41, APLIconSliderVolume, @"Clipping - decibels", NO);
...

```

> Appfigurate UI element example

<img src="Images/FloatSlider.png" width="375" height="110"/>

#### Objective-C float editable implementation

`FLOAT_PROPERTY_EDIT(propertyName, minValue, maxValue, regex, description, restart)`

The `float` property can be changed in Appfigurate using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, assign) float shotAccuracy;

@end

@implementation Configuration

FLOAT_PROPERTY_EDIT(shotAccuracy, -2.1, 4.1, @"", @"Shot accuracy", NO);
...
```

> Appfigurate UI element example

<img src="Images/FloatEdit.png" width="375" height="74"/>

#### Objective-C float list implementation

`FLOAT_PROPERTY_LIST(propertyName, description, restart, ...)`

The `float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `YES`, then the app will be restarted if the property value changes.


> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, assign) float rating;

@end

@implementation Configuration

FLOAT_PROPERTY_LIST(rating, @"Quality rating", NO, @{@"Low": @10.0, @"Average": @50.0, @"Excellent": @95.0});
...
```

> Appfigurate UI element example

<img src="Images/FloatList.png" width="375" height="72"/>

#### Objective-C float editable list implementation

`FLOAT_PROPERTY_LIST_EDIT(propertyName, minValue, maxValue, regex, description, restart, ...)`

The `float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.


> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, assign) float forwardServerTime;

@end

@implementation Configuration

FLOAT_PROPERTY_LIST_EDIT(forwardServerTime, 0.0, 366.0, @"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])?(?:\\.\\d+)?$", @"Forward server time (days)", NO, @{@"7 days": @7.0, @"1 month": @30.0, @"1 Year": @365.0});
...
```

> Appfigurate UI element example

<img src="Images/FloatListEdit.png" width="375" height="72"/>

## Swift (iOS, watchOS)

`Float` is a single-precision 4 byte floating-point type with an approximate range of 1.2E-38 to 3.4E+38. 

The default value of a `Float` is 0.0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Swift Float slider implementation

```swift
@FloatPropertySlider(min, max, icon, description, restart)
var propertyName: Float
```

The `Float` property can be changed in Appfigurate using a slider between minimum and maximum values. You can customize the minimum and maximum images using the `icon` parameter. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @FloatPropertySlider(min: 60.5, max: 120.41, icon: .volume, description: "Clipping - decibels", restart: false)
    var maxDecibel: Float
    ...
```

> Appfigurate UI element example

<img src="Images/FloatSlider.png" width="375" height="110"/>

#### Swift Float editable implementation

```swift
@FloatPropertyEdit(min, max, regex, description, restart)
var propertyName: Float
```

The `Float` property can be changed in Appfigurate using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @FloatPropertyEdit(min: -2.1, max: 4.1, regex: "", description: "Shot accuracy", restart: false)
    var shotAccuracy: Float
    ...
```

> Appfigurate UI element example

<img src="Images/FloatEdit.png" width="375" height="74"/>

#### Swift Float list implementation

```swift
@FloatPropertyList(description, restart, values)
var propertyName: Float
```

The `Float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `true`, then the app will be restarted if the property value changes.


> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @FloatPropertyList(description: "Quality rating", restart: true, values: ["Low": 10.0, "Average": 50.0, "Excellent": 95.0])
    var rating: Float
    ...
```

> Appfigurate UI element example

<img src="Images/FloatList.png" width="375" height="72"/>

#### Swift Float editable list implementation

```swift
@FloatPropertyListEdit(min, max, regex, description, restart, values)
var propertyName: Float
```

The `Float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
import AppfigurateLibrary

@objcMembers class Configuration: APLConfiguration {

    @FloatPropertyListEdit(min: 0.0, max: 366.0, regex: #"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])?(?:\.\d+)?$"#, description: "Forward server time (days)", restart: false, values: ["7 days": 7.0, "1 month": 30.0, "1 Year": 365.0])
    var forwardServerTime: Float
    ...
```

> Appfigurate UI element example

<img src="Images/FloatListEdit.png" width="375" height="72"/>

## Java (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

`float` is a single-precision 4 byte floating-point type with an approximate range of 1.2E-38 to 3.4E+38. 

The default value of a `float` is 0.0f. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Java float slider implementation

```java
@FloatPropertySlider(description, minValue, maxValue, sliderIcon, restart)
float propertyName;
```

The `float` property can be changed in Appfigurate using a slider between minimum and maximum values. You can customize the minimum and maximum images using the `sliderIcon` parameter. If `restart` is `true`, then the app will be restarted if the property value changes.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertySlider;
import nz.co.electricbolt.appfiguratelibrary.annotations.IconSlider;

public class AppConfiguration extends Configuration {

    @FloatPropertySlider(minValue = 60.5f, max = 120.41f, sliderIcon = IconSlider.IconSliderVolume, description = "Clipping - decibels", restart = false)
    public float maxDecibel;
    ...
```

> Appfigurate UI element example

<img src="Images/FloatSlider.png" width="375" height="110"/>

#### Java float editable implementation

```java
@FloatPropertyEdit(description, minValue, maxValue, regularExpression, restart)
float propertyName;
```

The `float` property can be changed in Appfigurate using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertyEdit;

public class AppConfiguration extends Configuration {

    @ FloatPropertyEdit(description = "Shot accuracy", minValue = -2.1f, maxValue = 4.1f, regularExpression = "", restart = false)
    public float shotAccuracy;
    ...
```

> Appfigurate UI element example

<img src="Images/FloatEdit.png" width="375" height="74"/>

#### Java float list implementation

```java
@FloatPropertyList(description, keys, values, restart)
float propertyName;
```

The `float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `true`, then the app will be restarted if the property value changes.


> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertyList;

public class AppConfiguration extends Configuration {

    @FloatPropertyList(description = "Quality rating", keys = {"Low", "Average", "Excellent"}, values = {10.0f, 50.0f, 95.0f}, restart = false)
    public float rating;
    ...
```

> Appfigurate UI element example

<img src="Images/FloatList.png" width="375" height="72"/>

#### Java float editable list implementation

```java
@FloatPropertyListEdit(description, regularExpression, minValue, maxValue, keys, values, restart)
float propertyName;
```

The `float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertyListEdit;

public class AppConfiguration extends Configuration {

    @FloatPropertyListEdit(description = "Forward server time (days)", minValue = 0.0f, maxValue = 366.0f, regularExpression = "^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])$", keys = {"7 days", "1 month", "1 Year"}, values = {7.0f, 30.0f, 365.0f})
    public float forwardServerTime;
    ...
```

> Appfigurate UI element example

<img src="Images/FloatListEdit.png" width="375" height="72"/>

## Kotlin (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

`Float` is a single-precision 4 byte floating-point type with an approximate range of 1.2E-38 to 3.4E+38. 

The default value of a `Float` is 0.0f. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Kotlin Float slider implementation

```kotlin
@FloatPropertySlider(description, minValue, maxValue, sliderIcon, restart)
var propertyName = 0.0f
```

The `Float` property can be changed in Appfigurate using a slider between minimum and maximum values. You can customize the minimum and maximum images using the `sliderIcon` parameter. If `restart` is `true`, then the app will be restarted if the property value changes.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertySlider
import nz.co.electricbolt.appfiguratelibrary.annotations.IconSlider

class AppConfiguration : Configuration() {

    @FloatPropertySlider(minValue = 60.5f, max = 120.41f, sliderIcon = IconSlider.IconSliderVolume, description = "Clipping - decibels", restart = false)
    var maxDecibel = 0.0f
    ...
```

> Appfigurate UI element example

<img src="Images/FloatSlider.png" width="375" height="110"/>

#### Kotlin Float editable implementation

```kotlin
@FloatPropertyEdit(description, minValue, maxValue, regularExpression, restart)
var propertyName = 0.0f
```

The `Float` property can be changed in Appfigurate using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertyEdit

class AppConfiguration : Configuration() {

    @FloatPropertyEdit(description = "Shot accuracy", minValue = -2.1f, maxValue = 4.1f, regularExpression = "", restart = false)
    var shotAccuracy = 0.0f
    ...
```

> Appfigurate UI element example

<img src="Images/FloatEdit.png" width="375" height="74"/>

#### Kotlin Float list implementation

```kotlin
@FloatPropertyList(description, keys, values, restart)
var propertyName = 0.0f
```

The `Float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `true`, then the app will be restarted if the property value changes.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertyList

class AppConfiguration : Configuration() {

    @FloatPropertyList(description = "Quality rating", keys = ["Low", "Average", "Excellent"], values = [10.0f, 50.0f, 95.0f], restart = false)
    var rating = 0.0f
    ...
```

> Appfigurate UI element example

<img src="Images/FloatList.png" width="375" height="72"/>

#### Kotlin Float editable list implementation

```kotlin
@FloatPropertyListEdit(description, regularExpression, minValue, maxValue, keys, values, restart)
var propertyName = 0.0f
```

The `Float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.FloatPropertyListEdit

class AppConfiguration : Configuration() {

    @FloatPropertyListEdit(description = "Forward server time (days)", minValue = 0.0f, maxValue = 366.0f, regularExpression = "^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])$", keys = ["7 days", "1 month", "1 Year"], values = [7.0f, 30.0f, 365.0f])
    var forwardServerTime = 0.0f
    ...
```

> Appfigurate UI element example

<img src="Images/FloatListEdit.png" width="375" height="72"/>

## Dart (Flutter for iOS, Flutter for Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The flutter `APLNativeConfiguration` class defers to the underlying platform `APLConfiguration` (iOS) or `nz.co.electricbolt.appfiguratelibrary.Configuration` (Android) subclass to read property values.

As Dart doesn't have a single-precision `float` data type, you should map to a double-precision `double` data type instead:

Dart property type | Objective-C property type | Swift property type | Java property type
--- | --- | --- | ---
**double** |float | Float | float
**double** | double | Double | double

#### Dart implementation

```dart
double get propertyName => nativeDouble('propertyName');
```

> Dart example

```dart
import 'package:appfiguratelibrary/appfiguratelibrary.dart';

public class Configuration extends APLNativeConfiguration {

    double get volumeRange => nativeDouble('volumeRange');
    ...
```