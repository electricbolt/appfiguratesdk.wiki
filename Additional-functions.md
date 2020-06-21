&nbsp;&nbsp;[APLVersion function](#aplversion-function)   
&nbsp;&nbsp;[APLAddConfigurationUpdatedListener function](#apladdconfigurationupdatedlistener-function)   
&nbsp;&nbsp;[APLRemoveConfigurationUpdatedListener function](#aplremoveconfigurationupdatedlistener-function)   
&nbsp;&nbsp;[APLAddConfigurationUpdatedBlock function](#apladdconfigurationupdatedblock-function)   
&nbsp;&nbsp;[APLRemoveConfigurationUpdatedBlock function](#aplremoveconfigurationupdatedblock-function)   
&nbsp;&nbsp;[APLSetLogging function](#aplsetlogging-function)   

### APLVersion function

> Objective-C

```objc
NSString* _Nonnull APLVersion(void)
```

> Swift

```swift
func APLVersion() -> String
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

Registers a delegate method that will be called back when Appfigurate has updated the configuration of the app or extension. See also [APLAddConfigurationUpdatedBlock](#apladdconfigurationupdatedblock-function) function for block based callback.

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
    self.tableView.reloadData()
}
...
```

### APLRemoveConfigurationUpdatedListener function

> Objective-C

```objc
void APLRemoveConfigurationUpdatedListener(_Nonnull id<APLConfigurationUpdated> target)`
```

> Swift

```swift
func APLRemoveConfigurationUpdatedListener(target: APLConfigurationUpdated)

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

When YES, debugging messages will be output to the console. The default is NO.
See also [APLLogging Info.plist](Advanced-configuration#apllogging-optional) key.
