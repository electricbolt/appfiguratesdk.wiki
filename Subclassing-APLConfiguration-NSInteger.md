&nbsp;&nbsp;[Objective-C NSInteger slider implementation](#objective-c-nsinteger-slider-implementation)   
&nbsp;&nbsp;[Objective-C NSInteger editable implementation](#objective-c-nsinteger-editable-implementation)   
&nbsp;&nbsp;[Objective-C NSInteger list implementation](#objective-c-nsinteger-list-implementation)   
&nbsp;&nbsp;[Objective-C NSInteger editable list implementation](#objective-c-nsinteger-editable-list-implementation)   

&nbsp;&nbsp;[Swift Int slider implementation](#swift-int-slider-implementation)   
&nbsp;&nbsp;[Swift Int editable implementation](#swift-int-editable-implementation)   
&nbsp;&nbsp;[Swift Int list implementation](#swift-int-list-implementation)   
&nbsp;&nbsp;[Swift Int editable list implementation](#swift-int-editable-list-implementation)  

## Objective-C

`NSInteger` is platform dependent, 32-bit signed values on 32-bit CPUs and 64-bit signed values on 64-bit CPUs. 

The default value of a `NSInteger` is 0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

`@property(assign) NSInteger propertyName;`

#### Objective-C NSInteger slider implementation

`INT_PROPERTY_SLIDER(propertyName, minValue, maxValue, icon, description, restart)`

The `NSInteger` property can be changed in Appfigurate using a `UISlider` between minimum and maximum values. You can customize the minimum and maximum images using the icon parameter. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) NSInteger volumeRange;
@end

@implementation Configuration
INT_PROPERTY_SLIDER(volumeRange, 50, 100, APLIconSliderVolume, NO, @"Limit volume level");
...
```

> Appfigurate UI element example

<img src="Images/IntSlider.png" width="375" height="110"/>

#### Objective-C NSInteger editable implementation

`INT_PROPERTY_EDIT(propertyName, minValue, maxValue, regex, description, restart)`

The `NSInteger` property can be changed in Appfigurate using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) NSInteger gameLevels;
@end

@implementation Configuration
INT_PROPERTY_EDIT(gameLevels, 1, 5, @"", @"Maximum number of game levels", NO);
...
```

> Appfigurate UI element example

<img src="Images/IntEdit.png" width="375" height="74"/>

#### Objective-C NSInteger list implementation

`INT_PROPERTY_LIST(propertyName, description, restart, ...)`

The `NSInteger` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) NSInteger rating;
@end

@implementation Configuration
INT_PROPERTY_LIST(rating, @"Quality rating", NO, @{@"Low":@10,@"Average":@50,@"Excellent":@95});
...
```

> Appfigurate UI element example

<img src="Images/IntList.png" width="375" height="72"/>

#### Objective-C NSInteger editable list implementation

`INT_PROPERTY_LIST_EDIT(propertyName, minValue, maxValue, regex, description, restart, ...)`

The `NSInteger` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) NSInteger availabilityDuration;
@end

@implementation Configuration
INT_PROPERTY_LIST_EDIT(availablityDuration, 0, 365, @"^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])$", @"Duration in days emails are available", NO, @{@"7 days":@7,@"1 month":@30,@"1 Year":@365});
...
```

> Appfigurate UI element example

<img src="Images/IntListEdit.png" width="375" height="72"/>

## Swift

`Int` is platform dependent, 32-bit signed values on 32-bit CPUs and 64-bit signed values on 64-bit CPUs. 

The default value of a `Int` is 0. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Swift Int slider implementation

```swift
@IntPropertySlider(min, max, icon, description, restart)
var propertyName: Int
```

The `Int` property can be changed in Appfigurate using a `UISlider` between minimum and maximum values. You can customize the minimum and maximum images using the icon parameter. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @IntPropertySlider(min: 50, max: 100, icon: .volume, description: "Limit volume level", restart: true)
    var volumeRange: Int
    ...
```

> Appfigurate UI element example

<img src="Images/IntSlider.png" width="375" height="110"/>

#### Swift Int editable implementation

@IntPropertyEdit(min, max, regex, description, restart)
var propertyName: Int

The `Int` property can be changed in Appfigurate using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @IntPropertyEdit(min: 1, max: 5, regex: "", description: "Maximum number of game levels", restart: false)
    var gameLevels: Int
    ...
```

> Appfigurate UI element example

<img src="Images/IntEdit.png" width="375" height="74"/>

#### Swift Int list implementation

```swift
@IntPropertyList(description, restart, values)
var propertyName: Int
```

The `Int` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @IntPropertyList(description: "Quality rating", restart: false, values: ["Low":10,"Average":50,"Excellent":95])
    var rating: Int
    ...
```

> Appfigurate UI element example

<img src="Images/IntList.png" width="375" height="72"/>

#### Swift Int editable list implementation

```swift
@IntPropertyListEdit(min, max, regex, description, restart, values)
var propertyName: Int
```

The `Int` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a `UITextField` between minimum and maximum values, and an optional regular expression validating input. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @IntPropertyListEdit(min: 0, max: 365, regex: "^(0?[0-9]?[0-9]|[1-2][0-9][0-9]|3[0-5][0-9]|36[0-5])$", description: "Duration in days emails are available", restart: false, values: ["7 days":7,"1 month":30,"1 Year":365])
    var availablityDuration: Int
    ...
```

> Appfigurate UI element example

<img src="Images/IntListEdit.png" width="375" height="72"/>
