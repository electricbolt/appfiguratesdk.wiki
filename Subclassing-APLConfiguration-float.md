&nbsp;&nbsp;[Objective-C float slider implementation](#objective-c-Float-slider-implementation)   
&nbsp;&nbsp;[Objective-C float editable implementation](#objective-c-Float-editable-implementation)   
&nbsp;&nbsp;[Objective-C float list implementation](#objective-c-Float-list-implementation)   
&nbsp;&nbsp;[Objective-C float editable list implementation](#objective-c-Float-editable-list-implementation)   

&nbsp;&nbsp;[Swift Float slider implementation](#swift-float-slider-implementation)   
&nbsp;&nbsp;[Swift Float editable implementation](#swift-float-editable-implementation)   
&nbsp;&nbsp;[Swift Float list implementation](#swift-float-list-implementation)   
&nbsp;&nbsp;[Swift Float editable list implementation](#swift-float-editable-list-implementation)   

## Objective-C

`float` is a 4 byte floating point type with an approximate range of 1.2E-38 to 3.4E+38. 

The default value of a `float` is 0.0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

`@property(assign) float propertyName;`

#### Objective-C float slider implementation

`FLOAT_PROPERTY_SLIDER(propertyName, minValue, maxValue, icon, description, restart)`

The `float` property can be changed in Appfigurate using a `UISlider` between minimum and maximum values. You can customize the minimum and maximum images using the icon parameter. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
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

The `float` property can be changed in Appfigurate using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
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
@interface Configuration : APLConfiguration
@property(nonatomic, assign) float rating;
@end

@implementation Configuration
FLOAT_PROPERTY_LIST(rating, @"Quality rating", NO, @{@"Low":@10.0,@"Average":@50.0,@"Excellent":@95.0});
...
```

> Appfigurate UI element example

<img src="Images/FloatList.png" width="375" height="72"/>

#### Objective-C float editable list implementation

`FLOAT_PROPERTY_LIST_EDIT(propertyName, minValue, maxValue, regex, description, restart, ...)`

The `float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.


> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) float forwardServerTime;
@end

@implementation Configuration
FLOAT_PROPERTY_LIST_EDIT(forwardServerTime, 0.0, 366.0, @"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])?(?:\\.\\d+)?$", @"Forward server time (days)", NO, @{@"7 days":@7.0,@"1 month":@30.0,@"1 Year":@365.0});
...
```

> Appfigurate UI element example

<img src="Images/FloatListEdit.png" width="375" height="72"/>

## Swift

`Float` is a 4 byte floating point type with an approximate range of 1.2E-38 to 3.4E+38. 

The default value of a `Float` is 0.0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Swift Float slider implementation

```swift
@FloatPropertySlider(min, max, icon, description, restart)
var propertyName: Float
```

The `Float` property can be changed in Appfigurate using a `UISlider` between minimum and maximum values. You can customize the minimum and maximum images using the icon parameter. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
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

The `Float` property can be changed in Appfigurate using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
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
@objcMembers class Configuration: APLConfiguration {
    @FloatPropertyList(description: "Quality rating", restart: true, values: ["Low":10.0,"Average":50.0,"Excellent":95.0])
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

The `Float` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @FloatPropertyListEdit(min: 0.0, max: 366.0, regex: #"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])?(?:\.\d+)?$"#, description: "Forward server time (days)", restart: false, values: ["7 days":7.0,"1 month":30.0,"1 Year":365.0])
    var forwardServerTime: Float
    ...
```

> Appfigurate UI element example

<img src="Images/FloatListEdit.png" width="375" height="72"/>
