[Objective-C actions](#objective-c)  
[Swift actions](#swift)  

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
