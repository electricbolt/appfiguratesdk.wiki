ACTION_METHOD macro implements custom executable actions. Any configuration properties you modify in the action method are persisted. Actions appear below properties in Appfigurate.

#### ACTION_METHOD implementation

`ACTION_METHOD(actionName, description) { ... }`

![Action](Images/Action.png)

Allows the custom executable action to be executed by Appfigurate.

> Objective-C example

```objc

@implementation Configuration

ACTION_METHOD(freshInstall, "Resets application to fresh install state") {
    NSUserDefaults* defs = [NSUserDefaults standardUserDefaults];
    NSDictionary* dict = [defs dictionaryRepresentation];
    for (id key in dict) {
        [defs removeObjectForKey:key];
    }
    [defs synchronize];
}
...
```
