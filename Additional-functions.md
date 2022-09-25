&nbsp;&nbsp;[APLVersion function](#aplversion-function)   
&nbsp;&nbsp;[APLAddConfigurationUpdatedListener function](#apladdconfigurationupdatedlistener-function)   
&nbsp;&nbsp;[APLRemoveConfigurationUpdatedListener function](#aplremoveconfigurationupdatedlistener-function)   
&nbsp;&nbsp;[APLAddConfigurationUpdatedBlock function](#apladdconfigurationupdatedblock-function)   
&nbsp;&nbsp;[APLRemoveConfigurationUpdatedBlock function](#aplremoveconfigurationupdatedblock-function)   
&nbsp;&nbsp;[APLSetLogging function](#aplsetlogging-function)   

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

### APLVersion function

> Objective-C

```objc
NSString* _Nonnull APLVersion(void)
```

> Swift

```swift
func APLVersion() -> String
```

> Java

```java
public class Appfigurate {
    public static @NonNull String version()
    ...
```

> Kotlin

```kotlin
class Appfigurate {
    companion object {
        fun version(): String
        ...
```

> Dart

```dart
String APLVersion()
```

Returns the version of the Appfigurate library in the format "major.minor.patch". e.g. "5.1.2"

### APLAddConfigurationUpdatedListener function

> Objective-C

```objc
APLAddConfigurationUpdatedListener(_Nonnull id<APLConfigurationUpdated> target)
```

> Swift

```swift
func APLAddConfigurationUpdatedListener(target: APLConfigurationUpdated)
```

> Java

```java
public class Appfigurate {
    public static void addConfigurationUpdatedListener(@NonNull ConfigurationUpdated target)
    ...
```

> Kotlin

```kotlin
class Appfigurate {
    companion object {
        fun addConfigurationUpdatedListener(target: ConfigurationUpdated)
        ...
```

> Dart

```dart
void APLAddConfigurationUpdatedListener(APLConfigurationUpdatedListener listener)
```

Registers a delegate method that will be called back when Appfigurate has updated the configuration of the app or extension. See also [APLAddConfigurationUpdatedBlock](#apladdconfigurationupdatedblock-function) function for block based callback.

*Objective-C, Swift*: if an action was executed, the `NSNotification.userInfo[APLConfigurationUpdatedAction]` will be a `NSString` of the action name. If the configuration was being updated or reset, then `NSNotification.userInfo` will be `nil`.

*Java, Kotlin, Dart*: if an action was executed, the `action` parameter will contain the action name. If the configuration was being updated or reset, then the `action` parameter will be `null`.

**:

> Objective-C example

```objc
#import "Appfigurate.h"

@interface ExampleViewController() <APLConfigurationUpdated>
@end

@implementation ExampleViewController

- (void) viewDidLoad {
    APLAddConfigurationUpdatedListener(self);
}

- (void) configurationUpdated:(NSNotification *)notification {
    if (notification.userInfo[APLConfigurationUpdatedAction] != nil) {
        NSLog(@"Configuration updated by action %@", notification.userInfo[APLConfigurationUpdatedAction]);
    } else {
        NSLog(@"Configuration updated");
    }
    [self.tableView reloadData];
}
...
```

> Swift example

```swift
class SwiftExampleViewController: UITableViewController, APLConfigurationUpdated {

override func viewDidLoad() {
    APLAddConfigurationUpdatedListener(self)
}

func configurationUpdated(_ notification: Notification?) {
    if let action = notification?.userInfo?[APLConfigurationUpdatedAction] {
        print("Configuration updated by action \(action)")
    } else {
        print("Configuration updated")
    }
    self.tableView.reloadData()
}
...
```

> Java example

```java
Appfigurate.addConfigurationUpdatedListener((String action) -> {
    if (action != null) {
        System.out.println("Configuration updated by action " + action);
    } else {
        System.out.println("Configuration updated");
    }
    adapter.notifyDataSetChanged();
});
```

> Kotlin example

```kotlin
Appfigurate.addConfigurationUpdatedListener { action: String? ->
    if (action != null) {
        println("Configuration updated by action $action")
    } else {
        println("Configuration updated")
    }
    (adapter as ConfigurationAdapter).notifyDataSetChanged()
}
```

> Dart example

```dart
class _MyHomePageState extends State<MyHomePage> {

    @override
    void initState() {
        super.initState();
        APLAddConfigurationUpdatedListener(configurationUpdated);
    }

    @override
    void dispose() {
        APLRemoveConfigurationUpdatedListener(configurationUpdated);
        super.dispose();
    }

    void configurationUpdated(String? action) {
        if (action != null) {
            print('Configuration updated by action $action');
        } else {
            print('Configuration updated');
        }
        setState(() {});
    }
    ...
```

### APLRemoveConfigurationUpdatedListener function

> Objective-C

```objc
void APLRemoveConfigurationUpdatedListener(_Nonnull id<APLConfigurationUpdated> target)
```

> Swift

```swift
func APLRemoveConfigurationUpdatedListener(target: APLConfigurationUpdated)
```

> Java

```java
public class Appfigurate {
    public static void removeConfigurationUpdatedListener(@NonNull ConfigurationUpdated target)
    ...
```

> Kotlin

```kotlin
class Appfigurate {
    companion object {
        fun removeConfigurationUpdatedListener(target: ConfigurationUpdated)
        ...
```

> Dart

```dart
void APLRemoveConfigurationUpdatedListener(APLConfigurationUpdatedListener listener)
```

Unregisters the delegate method that will be called back when Appfigurate has updated the configuration of the app or extension. See also [APLRemoveConfigurationUpdatedBlock](#aplremoveconfigurationupdatedblock-function) function.

You may optionally call this method before the target is deallocated.

### APLAddConfigurationUpdatedBlock function

> Objective-C

```objc
id<NSObject> APLAddConfigurationUpdatedBlock(_Nonnull APLConfigurationUpdatedBlock block)
```

> Swift

```swift
func APLAddConfigurationUpdatedBlock(block: APLConfigurationUpdatedBlock) -> NSObjectProtocol
```

Registers a block that will be called back when Appfigurate has updated the configuration of the app or extension. Returns an opaque object to act as the observer to be passed into the `APLRemoveConfigurationUpdateBlock` function. See also [APLAddConfigurationUpdatedListener](#apladdconfigurationupdatedlistener-function) function for delegate based callback.

> Objective-C example

```objc
#import "Appfigurate.h"

@implementation ExampleViewController

- (void) viewDidLoad {
    APLAddConfigurationUpdatedListener(^(NSNotification *notification) {
        [self.tableView reloadData];
    });
}
...
```

> Swift example

```swift
class SwiftExampleViewController: UITableViewController {

override func viewDidLoad() {
    APLAddConfigurationUpdatedBlock { (Notification?) in
        self.tableView.reloadData()
    }
}
...
```

### APLRemoveConfigurationUpdatedBlock function

> Objective-C

```objc
void APLRemoveConfigurationUpdatedBlock(_Nonnull id<NSObject> observer)
```

> Swift

```swift
func APLRemoveConfigurationUpdatedBlock(observer: NSObjectProtocol)
```

Unregisters the block that will be called back when Appfigurate has updated 
the configuration of the app or extension. You must call this method before the block is deallocated. The observer argument is the result of 
`APLAddConfigurationUpdatedBlock()`. See also [APLRemoveConfigurationUpdatedListener](#aplremoveconfigurationupdatedlistener-function) function for delegate based callback.

### APLSetLogging function

> Objective-C

```objc
void APLSetLogging(BOOL logging)
```

> Swift

```swift
func APLSetLogging(logging: Bool)
```

> Java

```java
public class Appfigurate {
    public static void setLogging(boolean logging)
    ...
```

> Kotlin

```kotlin
class Appfigurate {
    companion object {
        fun setLogging(logging: Boolean)
        ...
```

> Dart

```dart
Future<void> APLSetLogging(bool logging) async
```

When `YES/true`, debugging messages will be output to the console. The default is `NO/false`.
See also [APLLogging Info.plist](Advanced-configuration#apllogging-optional) key.
