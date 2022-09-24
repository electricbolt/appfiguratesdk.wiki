[Objective-C actions](#objective-c)  
[Swift actions](#swift)  
[Java actions](#java)  
[Kotlin actions](#kotlin)  
[Dart actions](#dart)

## Objective-C

ACTION_METHOD macro implements custom executable actions. Any configuration properties you modify in the action method are persisted. Actions appear below properties in Appfigurate.

#### Objective-C ACTION_METHOD implementation

`ACTION_METHOD(actionName, description, restart) { ... }`

Allows the custom executable action to be executed by Appfigurate. If `restart` is `YES` then the app will be restarted after the action method is executed.

> Objective-C example

```objc

@implementation Configuration

ACTION_METHOD(freshInstall, "Resets application to fresh install state", NO) {
    NSUserDefaults* defs = [NSUserDefaults standardUserDefaults];
    NSDictionary* dict = [defs dictionaryRepresentation];
    for (id key in dict) {
        [defs removeObjectForKey: key];
    }
    [defs synchronize];
}
...
```

> Appfigurate UI element example

<img src="Images/Action.png" width="375" height="103"/>

## Swift

As you cannot annotate a Swift method with a property wrapper, your action methods must be specified manually. Any configuration properties you modify in the action method are persisted. Actions appear below properties in Appfigurate.

#### Swift implementation

Replace `XXX` with the name of your action (e.g. `freshInstall`)

```swift
func XXXDescription() -> String
func XXXAction()
func XXXRestart() -> Bool
```

Allows the custom executable action to be executed by Appfigurate. If you return `true` from your `XXXRestart()` method, then the app will be restarted after the action method is executed.

> Swift example

```swift

@objcMembers class Configuration: APLConfiguration {

    func freshInstallDescription() -> String {
        return "Resets application to fresh install state"
    }
    
    func freshInstallAction() {
        let defs = UserDefaults.standard
        let dict = defs.dictionaryRepresentation()
        for key in dict.keys {
            defs.removeObject(forKey: key)
        }
        defs.synchronize()
    }

    func freshInstallRestart() -> Bool {
        return false
    }
    ...
```

> Appfigurate UI element example

<img src="Images/Action.png" width="375" height="103"/>

## Java

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

@ActionMethod annotation implements custom executable actions. Any configuration properties you modify in the action method are persisted. Actions appear below properties in Appfigurate.

#### Java @ActionMethod implementation

`@ActionMethod(description, restart)`

Allows the custom executable action to be executed by Appfigurate. If restart is true then the app will be restarted after the action method is executed.

> Java example

```java
    @ActionMethod(description = "Resets application to fresh install state", restart = false)
    public void freshInstall() {
       SharedPreferences preferences = context.getSharedPreferences("storage", MODE_PRIVATE);
       SharedPreferences.Editor editor = preferences.edit();
       editor.clear();
       editor.apply();
    }
```

> Appfigurate UI element example

<img src="Images/Action.png" width="375" height="103"/>

## Kotlin

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

@ActionMethod annotation implements custom executable actions. Any configuration properties you modify in the action method are persisted. Actions appear below properties in Appfigurate.

#### Kotlin @ActionMethod implementation

`@ActionMethod(description, restart)`

Allows the custom executable action to be executed by Appfigurate. If restart is true then the app will be restarted after the action method is executed.

> Kotlin example

```kotlin
    @ActionMethod(description = "Resets application to fresh install state", restart = false)
    fun freshInstall() {
       var preferences = context.getSharedPreferences("storage", Context.MODE_PRIVATE)
       var editor = preferences.edit()
       editor.clear()
       editor.apply()
    }
```

> Appfigurate UI element example

<img src="Images/Action.png" width="375" height="103"/>

## Dart

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

When an action is executed in the underlying native `APLConfiguration` (iOS) or `nz.co.electricbolt.appfiguratelibrary.Configuration` (Android) subclass, Flutter is also notified. Override the `actionExecuted(action)` method in `APLNativeConfiguration` as follows to receive the action:

> Dart example

```dart
class ExampleConfiguration extends APLNativeConfiguration {
  factory ExampleConfiguration() => _instance;

  static final ExampleConfiguration _instance = ExampleConfiguration._internal();

  ExampleConfiguration._internal();

  @override
  void actionExecuted(String action) {
    if (action == 'freshInstall') {
      ...
    }
  }
...
```