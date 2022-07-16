&nbsp;&nbsp;[Application startup](#application-startup)   
&nbsp;&nbsp;&nbsp;&nbsp;[iOS apps without Flutter](#ios-apps-without-flutter)   
&nbsp;&nbsp;&nbsp;&nbsp;[iOS apps with Flutter](#ios-apps-with-flutter)   
&nbsp;&nbsp;&nbsp;&nbsp;[iOS app extensions](#ios-app-extensions)   
&nbsp;&nbsp;&nbsp;&nbsp;[watchOS app extensions](#watchos-app-extensions)   
&nbsp;&nbsp;&nbsp;&nbsp;[watchOS intent extensions](#watchos-intent-extensions)   
&nbsp;&nbsp;&nbsp;&nbsp;[Android apps](#android-apps)   
&nbsp;&nbsp;&nbsp;&nbsp;[Flutter apps](#flutter-apps)   
&nbsp;&nbsp;[Info.plist configuration](#infoplist-configuration-ios-watchos)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLLogging](#apllogging-optional)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLKeychainAccessibility](#aplkeychainaccessibility-optional)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLKeychainAccessGroup](#aplkeychainaccessgroup-optional)   
&nbsp;&nbsp;&nbsp;&nbsp;[Key availability by platform](#key-availability-by-platform)   
&nbsp;&nbsp;[AndroidManifest.xml configuration](#androidmanifestxml-configuration-android)   
&nbsp;&nbsp;[WCSession](#wcsession)   
&nbsp;&nbsp;[Standard Info.plist behaviour](#standard-infoplist-behaviour)   

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

## Application startup

### iOS apps without Flutter

- Add Info.plist URL scheme mapping.
- Call `APLApplicationDidFinishLaunchingWithOptions()` in your app delegate's `application:didFinishLaunchingWithOptions:` method.
- Call `APLApplicationOpenURL()` in your app delegate's `application:openURL:options:` method.
- If you are using window scenes (iPadOS 13+), call `APLApplicationOpenURL()` in your scene delegate's `scene:openURLContexts:` method.

> Info.plist example

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>appfigurate.Example</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>example</string>
        </array>
    </dict>
</array>
```

> Objective-C UIApplicationDelegate example

```objc
- (BOOL) application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
    if (APLApplicationOpenURL(url) == YES) {
        return YES;
    }
    return NO;
}

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    APLApplicationDidFinishLaunchingWithOptions(launchOptions);
    return YES;
}
```

> Objective-C UIWindowSceneDelegate example

```objc
- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts API_AVAILABLE(ios(13.0)) {
    NSURL *url = [[[URLContexts allObjects] firstObject] URL];
    if (url != nil) {
        APLApplicationOpenURL(url);
    }
}
```

> Swift UIApplicationDelegate example

```swift
func application(_ application: UIApplication, open url: URL, sourceApplication: String?, annotation: Any) -> Bool {
    if APLApplicationOpenURL(url) {
        return true
    }
    return false
}

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    APLApplicationDidFinishLaunchingWithOptions(launchOptions)
    return true
}
```

> Swift UIWindowSceneDelegate example

```swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    if let url = URLContexts.first?.url {
        APLApplicationOpenURL(url)
    }
}
```

### iOS apps with Flutter

- Add Info.plist URL scheme mapping.
- You do not need to call `APLApplicationOpenURL` or `APLApplicationDidFinishLaunchingWithOptions` as they're implicity called by the iOS Flutter Plugin.

> Info.plist example

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>appfigurate.Example</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>example</string>
        </array>
    </dict>
</array>
```

### iOS app extensions

iOS app extensions don't have any additional startup requirements.

### watchOS app extensions

- Call `APLApplicationDidFinishLaunching()` in your extension delegate's
  `applicationDidFinishLaunching` method.

> Objective-C WKExtensionDelegate example

```objc
- (void) applicationDidFinishLaunching {
    APLApplicationDidFinishLaunching();
}
```

> Swift WKExtensionDelegate example

```swift
func applicationDidFinishLaunching {
    APLApplicationDidFinishLaunching()
}
```

### watchOS intent extensions

watchOS intent extensions don't have any additional startup requirements.

### Android apps

Android app's don't have any methods to call during startup. There are however two mandatory elements you need to add into [AndroidManifest.xml](#androidmanifestxml-configuration-android).

### Flutter apps

In addition to iOS and Android native integration, your Flutter app must *also* perform the following:

Call `AppfigurateLibrary.initialize()` in `main()` and wait for it to return.

> Dart main.dart example

```dart
void main() async {
  await AppfigurateLibrary.initialize();
  runApp(const MyApp());
}
```

## Info.plist configuration (iOS, watchOS)

#### APLLogging (optional)

To enable debug logging in the Appfigurate library early on, add the `APLLogging` key to the Info.plist file(s).

> Info.plist example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
     <key>APLLogging</key>
     <true/>
     ...
```

The default value of `APLLogging` is false. You should not need to enable this to true unless you are having trouble integrating the library. It is best practice not to ship an app with this key set to true.

You can also call [APLSetLogging()](Additional-functions#aplsetlogging-function) function to achieve the same result in code.

#### APLKeychainAccessibility (optional)

The `APLKeychainAccessibility` key affects the access level of any configuration data stored in the keychain. Best practice is to use the most restrictive option that is compatible with your app and extension.

Value                | Description
---------------------|-----------------------------------------
WhenUnlocked | Configuration can only be accessed while the device is unlocked. Will migrate to a new device when restored from an encrypted backup.
AfterFirstUnlock | Configuration can only be accessed once the device has been unlocked after a restart. Will migrate to a new device when restored from an encrypted backup.
Always | Configuration can always be accessed regardless of the lock state of the device. Will migrate to a new device when restored from an encrypted backup.
WhenPasscodeSetThisDeviceOnly | Configuration can only be accessed while the device is unlocked.
WhenUnlockedThisDeviceOnly | Configuration can only be accessed while the device is unlocked.
AfterFirstUnlockThisDeviceOnly | Configuration can only be accessed once the device has been unlocked after a restart.
AlwaysThisDeviceOnly | Configuration can always be accessed regardless of the lock state of the device.

> Info.plist example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
     <key>APLKeychainAccessibility</key>
     <string>AfterFirstUnlock</string>
     ...
```

The default value of `APLKeychainAccessibility` is `Always`.

#### APLKeychainAccessGroup (optional)

*iOS*: In order to share configuration between an iOS app and an iOS app extension, Keychain Sharing must be enabled in both the app and app extension's Capabilities tabs.

*watchOS*: In order to share configuration between a watchOS app extension and a watchOS intent extension, Keychain Sharing must be enabled in both the app extension and intent extension's Capabilities tabs.

<img src="Images/KeychainSharing.png" width="694" height="149"/>

The `APLKeychainAccessGroup` key must contain the same value as the Keychain Groups value.

> Info.plist example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
     <key>APLKeychainAccessGroup</key>
     <string>nz.co.electricbolt.appfigurateexample.shared</string>
     ...
```

If the `APLKeychainAccessGroup` key is not defined, then keychain access group functionality is not used. Do not specify an empty or otherwise invalid `APLKeychainAccessGroup` value.
 
### Key availability by platform

Key                                  | iOS app | iOS app extension | watchOS app extension | watchOS intent extension
----------------------------------------|---------|-------------------|--------------|--------------------
APLConfigurationClass | <img src="Images/greentick.png" width="20" height="20"/> | 1 | <img src="Images/greentick.png" width="20" height="20"/> | 2
APLLogging | <img src="Images/greentick.png" width="20" height="20"/> | 1 | <img src="Images/greentick.png" width="20" height="20"/> | 2
APLKeychainAccessibility | <img src="Images/greentick.png" width="20" height="20"/> | 1 | <img src="Images/greentick.png" width="20" height="20"/> | 2
APLKeychainAccessGroup | <img src="Images/greentick.png" width="20" height="20"/> | 1 | <img src="Images/greentick.png" width="20" height="20"/> | 2

1=iOS app extensions automatically use the `Info.plist` file from the containing app - you do not need to modify the iOS app extension's `Info.plist` file.

2=watchOS intent extensions automatically use the `Info.plist` file from the containing watch app extension - you do not need to modify the watchOS intent extension's `Info.plist` file.

## AndroidManifest.xml configuration (Android)

Add the following the your app's AndroidMainfest.xml inside the `application`:

- Add `<meta-data android:name="APLConfigurationSubclass" android:value="className"/>` into AndroidManifest.xml. You can specify either: 1). a fully qualified class name, 2). a partial package followed by a class name.

- Add a `provider` with your unique `android:authorities` value. This value is the URL scheme that you enter in `≡ ‣ <your app name here> ‣ URL scheme`. The `android:name` must be `"nz.co.electricbolt.appfiguratelibrary.CommandContentProvider"`. The `android:exported` value must be `true`.

> AndroidManifest.xml example

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools" package="nz.co.electricbolt.appfigurateexample">

    <application
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:theme="@style/AppTheme">

        <meta-data
                android:name="APLConfigurationSubclass"
                android:value=".ExampleConfiguration"/>
        <provider
                android:authorities="example"
                android:name="nz.co.electricbolt.appfiguratelibrary.CommandContentProvider"
                android:exported="true">
        </provider>
...        
```

#### APLLogging (optional)

To enable debug logging in the Appfigurate library early on, add the `APLLogging` meta-data to the AndroidManifest.xml file:

> AndroidManifest.xml example

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools" package="nz.co.electricbolt.appfigurateexample">

    <application
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:theme="@style/AppTheme">

        <meta-data
                android:name="APLLogging"
                android:value="true"/>

```

The default value of `APLLogging` is false. You should not need to enable this to true unless you are having trouble integrating the library. It is best practice not to ship an app with this key set to true.

You can also call [Appfigurate.setLogging()](Additional-functions#aplsetlogging-function) function to achieve the same result in code.

## WCSession (watchOS)

If your watch app already has a `WCSessionDelegate`, then call the `APLSessionDidReceiveMessage()` method as follows to allow Appfigurate library to receive configuration data from the Appfigurate app on the paired iPhone.

> Objective-C example
 
```objc
- (void) session: (WCSession*) session didReceiveMessage: (NSDictionary<NSString*,id>*) message
    replyHandler: (void (^)(NSDictionary<NSString*,id>*)) replyHandler {
    NSDictionary* reply = APLSessionDidReceiveMessage(message);
    if (reply != nil)
        replyHandler(reply);
    else
        ...
```

> Swift example

```swift
func session(_ session: WCSession, didReceiveMessage message: [String : Any], replyHandler: @escaping ([String : Any]) -> Void) {
	let reply = APLSessionDidReceiveMessage(message)
	if reply != nil
		replyHandler(reply)
	else
	    ...
```
If your watch app does not use `WCSessionDelegate` then a default implementation is provided.

## Standard Info.plist behaviour (iOS, watchOS)

#### CFBundleDisplayName

The standard key `CFBundleDisplayName` (if specified) will be used to populate the name of the app in Appfigurate. If not specified, then the `CFBundleName` value is used.

#### CFBundleShortVersionString

The standard key `CFBundleShortVersionString` (if specified) will be used to populate the version of the app in Appfigurate. If not specified, then the `CFBundleVersion` value is used.

#### CFBundleIcons

To populate the icon of the app in Appfigurate, the following search order is used: `CFBundleIcons`,`CFBundleIconFiles`,`CFBundleIconFile`.

For iOS, the search order of app icon sizes is: 60x60@2x, 60x60@3x, 76x76@2x, 83.5x83.5@2x, 60x60@1x, 76x76@1x

For watchOS, the search order of app icon sizes is: 40x40@2x

