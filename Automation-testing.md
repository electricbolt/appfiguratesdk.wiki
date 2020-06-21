&nbsp;&nbsp;[Add APLConfiguration subclass to UI testing bundle](#step-1-add-aplconfiguration-subclass-to-ui-testing-bundle)   
&nbsp;&nbsp;[Ensure allowInvalidSignatures returns YES](#step-2-ensure-allowinvalidsignatures-returns-yes)   
&nbsp;&nbsp;[Add a UIInterruptionMonitor](#step-3-add-a-uiinterruptionmonitor)   
&nbsp;&nbsp;[Create instance of APLConfiguration subclass](#step-4-create-instance-of-aplconfiguration-subclass)   
&nbsp;&nbsp;[Apply configuration to XCUIApplication](#step-5-apply-configuration-to-xcuiapplication)   
&nbsp;&nbsp;[Additional automation launch methods](#additional-automation-launch-methods)   

Appfigurate can change the configuration of an iOS app being automation tested using `XCTestCase`.

An example UI testing bundle `AppfigurateExampleUITests` is available in `AppfigurateExample`. To test, ensure `AppfigurateExample (ObjC iOS)` or `AppfigurateExample (Swift iOS)` is selected as the scheme, then long tap the run button to show more options and tap `Test` (⌘U).

<img src="Images/AppfigurateExampleUITestsSchemeTest.png" width="478" height="123"/>

As your target app links `AppfigurateLibrary.xcframework`, Xcode will automatically make the framework available for the testing target.

### Step 1. Add APLConfiguration subclass to UI testing bundle

Tap on your `APLConfiguration` subclass in the project navigator. In File inspector ‣ Target membership, tick on your UI testing bundle.

<img src="Images/AppfigurateExampleUITestsTarget.png" width="260" height="350"/>

### Step 2. Ensure allowInvalidSignatures returns YES

In your `APLConfiguration` subclass, ensure that your [allowInvalidSignatures](https://www.electricbolt.co.nz/api/Classes/APLConfiguration.html#/c:objc(cs)APLConfiguration(im)allowInvalidSignatures) method returns `YES` when running automation tests. (Test schemes are by default run with a DEBUG build).

### Step 3. Add a UIInterruptionMonitor

When the configuration is applied to the application on launch, the standard Appfigurate 'Configuration applied' alert is displayed. You can optionally add an `UIInterruptionMonitor` to your `XCTestCase` to automatically dismiss this alert.

> Objective-C example

```objective-c
[self addUIInterruptionMonitorWithDescription: @"Appfigurate" handler: ^(XCUIElement *alert) {
  [alert.buttons[@"OK"] tap];
  [alert.buttons[@"Ignore"] tap];
  return YES;
}];
```

> Swift example

```swift
addUIInterruptionMonitor(withDescription: "Appfigurate") { alert -> Bool in
  alert.buttons["OK"].tap()
  alert.buttons["Ignore"].tap()
  return true
}
```

### Step 4. Create instance of APLConfiguration subclass

* Create an instance of your `APLConfiguration` subclass in your `XCTestCase`. A good place to do this in the setUp method.
* Set the properties required to be applied to your app to allow it to be tested correctly.

> Objective-C example

```objective-c
ExampleConfiguration* c = [ExampleConfiguration new];
c.boolean = NO;
c.string_Textfield = @"thursday";
```

> Swift example

```swift
let c = ExampleConfiguration()
c.boolean = false
c.string_Textfield = "thursday"
```

### Step 5. Apply configuration to XCUIApplication

* Apply the result of `APLConfiguration` [automationLaunchArguments](https://www.electricbolt.co.nz/api/Classes/APLConfiguration.html#/c:objc(cs)APLConfiguration(im)automationLaunchArguments) method to `XCUIApplication launchArguments` property.
* Launch your app.

> Objective-C example

```objective-c
app = [XCUIApplication new];
app.launchArguments = [c automationLaunchArguments];
[app launch];
```

> Swift example

```swift
app = XCUIApplication()
app.launchArguments = c.automationLaunchArguments()
app.launch()
```

Once your app is launched, the configuration you set in Step 3 will be applied before executing each test case.

### Additional automation launch methods

See also [automationLaunchArgumentsReset](https://www.electricbolt.co.nz/api/Classes/APLConfiguration.html#/c:objc(cs)APLConfiguration(im)automationLaunchArgumentsReset) and [automationLaunchArgumentsWithAction](https://www.electricbolt.co.nz/api/Classes/APLConfiguration.html#/c:objc(cs)APLConfiguration(im)automationLaunchArgumentsWithAction) methods of `APLConfiguration`.
