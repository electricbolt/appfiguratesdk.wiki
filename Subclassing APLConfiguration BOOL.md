&nbsp;&nbsp;[Objective-C BOOL switch implementation](#objective-c-bool-switch-implementation)   

&nbsp;&nbsp;[Swift Bool switch implementation](#swift-bool-switch-implementation)   

## Objective-C

`BOOL` properties must be either `YES` or `NO`. The default value of a `BOOL` property is `NO`. You can change the default value of the property by assigning a new value in an overridden `reset` method.

`BOOL` properties should be declared in your `APLConfiguration` subclass header file as follows:

`@property(assign) BOOL propertyName;`

#### Objective-C BOOL switch implementation

`BOOL_PROPERTY(propertyName, description, restart)`

Allows the `BOOL` property to be changed in Appfigurate using a `UISwitch`. If `restart` is `YES`, then the app will be restarted if the property value changes.

> Objective-C example

```objc
@interface Configuration : APLConfiguration
@property(nonatomic, assign) BOOL logging;
@end

@implementation Configuration
BOOL_PROPERTY(logging, @"Enable debug logging to console", NO);
...
```

> Appfigurate UI element example

<img src="Images/UISwitch.png" width="375" height="72"/>

## Swift

`Bool` properties must be either `true` or `false`. The default value of a `Bool` property is `false`. You can change the default value of the property by assigning a new value in an overridden `reset` method.

#### Swift Bool switch implementation

```swift
@BoolProperty(description, restart)
var propertyName: Bool
```

Allows the `Bool` property to be changed in Appfigurate using a `UISwitch`. If `restart` is `true`, then the app will be restarted if the property value changes.

> Swift example

```swift
@objcMembers class Configuration: APLConfiguration {
    @BoolProperty(description: "Enable debug logging to console", restart: false)
    var logging: Bool
    ...
```

> Appfigurate UI element example

<img src="Images/UISwitch.png" width="375" height="72"/>
