&nbsp;&nbsp;[Objective-C double slider implementation](#objective-c-double-slider-implementation)   
&nbsp;&nbsp;[Objective-C double editable implementation](#objective-c-double-editable-implementation)   
&nbsp;&nbsp;[Objective-C double list implementation](#objective-c-double-list-implementation)   
&nbsp;&nbsp;[Objective-C double editable list implementation](#objective-c-double-editable-list-implementation)   


&nbsp;&nbsp;[Swift Double slider implementation](#swift-double-slider-implementation)   
&nbsp;&nbsp;[Swift Double editable implementation](#swift-double-editable-implementation)   
&nbsp;&nbsp;[Swift Double list implementation](#swift-double-list-implementation)   
&nbsp;&nbsp;[Swift Double editable list implementation](#swift-double-editable-list-implementation)   

## Objective-C

`double` is an 8 byte floating point type with an approximate range of 2.3E-308 to 1.7E+308. 

The default value of a `double` is 0.0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

`@property(assign) double propertyName;`

#### Objective-C double slider implementation

`DOUBLE_PROPERTY_SLIDER(propertyName, minValue, maxValue, icon, description, restart)`

The `double` property can be changed in Appfigurate using a `UISlider` between minimum and maximum values. You can customize the minimum and maximum images using the icon parameter. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) double maxDecibel;
@end

@implementation Configuration
DOUBLE_PROPERTY_SLIDER(maxDecibel, 60.5, 120.41, APLIconSliderVolume, @"Clipping - decibels", NO);
...
```

> Appfigurate UI element example

<img src="Images/DoubleSlider.png" width="375" height="110"/>

#### Objective-C double editable implementation

`DOUBLE_PROPERTY_EDIT(propertyName, minValue, maxValue, regex, description, restart)`

The `double` property can be changed in Appfigurate using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) double shotAccuracy;
@end

@implementation Configuration
DOUBLE_PROPERTY_EDIT(shotAccuracy, -2.1, 4.1, @"", @"Shot accuracy");
...
```

> Appfigurate UI element example

<img src="Images/DoubleEdit.png" width="375" height="72"/>

#### Objective-C double list implementation

`DOUBLE_PROPERTY_LIST(propertyName, description, restart, ...)`

The `double` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) double rating;
@end

@implementation Configuration
DOUBLE_PROPERTY_LIST(rating, @"Quality rating", NO, @{@"Low":@10.0,@"Average":@50.0,@"Excellent":@95.0});
...
```

> Appfigurate UI element example

<img src="Images/DoubleList.png" width="375" height="72"/>

#### Objective-C double editable list implementation

`DOUBLE_PROPERTY_LIST_EDIT(propertyName, minValue, maxValue, regex, description, restart, ...)`

The `double` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) double forwardServerTime;
@end

@implementation Configuration
DOUBLE_PROPERTY_LIST_EDIT(forwardServerTime, 0.0, 366.0, @"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])?(?:\\.\\d+)?$", @"Forward server time (days)", NO, @{@"7 days":@7.0,@"1 month":@30.0,@"1 Year":@365.0});
...
```

> Appfigurate UI element example

<img src="Images/DoubleListEdit.png" width="375" height="72"/>

## Swift

`Double` is an 8 byte floating point type with an approximate range of 2.3E-308 to 1.7E+308. 

The default value of a `Double` is 0.0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Swift Double slider implementation

```swift
@DoublePropertySlider(min, max, icon, description, restart)
var propertyName: Double
```

The `Double` property can be changed in Appfigurate using a `UISlider` between minimum and maximum values. You can customize the minimum and maximum images using the icon parameter. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @DoublePropertySlider(min: 60.5, max: 120.41, icon: .volume, description: "Clipping - decibels", restart: false)
    var maxDecibel: Double
    ...
```

> Appfigurate UI element example

<img src="Images/DoubleSlider.png" width="375" height="110"/>

#### Swift Double editable implementation

```swift
@DoublePropertyEdit(min, max, regex, description, restart)
var propertyName: Double
```

The `Double` property can be changed in Appfigurate using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @DoublePropertyEdit(min: -2.1, max: 4.1, regex: "", description: "Shot accuracy", restart: false)
    var shotAccuracy: Double
    ...
```

> Appfigurate UI element example

<img src="Images/DoubleEdit.png" width="375" height="72"/>

#### Swift Double list implementation

```swift
@DoublePropertyList(description, restart, values)
var propertyName: Double
```

The `Double` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @DoublePropertyList(description: "Quality rating", restart: true, values: ["Low":10.0,"Average":50.0,"Excellent":95.0])
    var rating: Double
    ...
```

> Appfigurate UI element example

<img src="Images/DoubleList.png" width="375" height="72"/>

#### Swift Double editable list implementation

```swift
@DoublePropertyListEdit(min, max, regex, description, restart, values)
var propertyName: Double
```

The `Double` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @DoublePropertyListEdit(min: 0.0, max: 366.0, regex: #"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])?(?:\.\d+)?$"#, description: "Forward server time (days)", restart: false, values: ["7 days":7.0,"1 month":30.0,"1 Year":365.0])
    var forwardServerTime: Double
    ...
```

> Appfigurate UI element example

<img src="Images/DoubleListEdit.png" width="375" height="72"/>
