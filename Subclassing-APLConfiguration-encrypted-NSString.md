&nbsp;&nbsp;[Encryption best practice](#encryption-best-practice)   

&nbsp;&nbsp;[Objective-C NSString editable list implementation](#objective-c-nsstring-editable-list-implementation)   
&nbsp;&nbsp;[Objective-C ENCRYPTED_STRING macro](#objective-c-encrypted_string-macro)   
&nbsp;&nbsp;[Objective-C ENCRYPTED_STRING_IOS_WATCHOS macro](#objective-c-encrypted_string_ios_watchos-macro)   

&nbsp;&nbsp;[Swift String editable list implementation](#swift-string-editable-list-implementation)   
&nbsp;&nbsp;[Swift ENCRYPTED_STRING function](#swift-encrypted_string-function)   
&nbsp;&nbsp;[Swift ENCRYPTED_STRING_IOS_WATCHOS function](#swift-encrypted_string_ios_watchos-function)   

&nbsp;&nbsp;[Java BuildConfig.ENCRYPTED constant](#java-buildconfigencrypted-build-constant)   
&nbsp;&nbsp;[Java String editable list implementation](#java-string-editable-list-implementation)    

&nbsp;&nbsp;[Kotlin String editable list implementation](#kotlin-string-editable-list-implementation)    

&nbsp;&nbsp;[Dart implementation](#dart-implementation)    

## Encryption best practice

#### iOS, watchOS

Using `ENCRYPTED_STRING` and `ENCRYPTED_STRING_IOS_WATCHOS` guarantees that the plain text of the list item values will not be included in the resulting application binary, only the cipher text. The cipher text can only be decrypted by Appfigurate using the correct private key.

You can verify that the plain text is not included in the `RELEASE` application binary using the macOS `strings` tool as follows:

> Terminal

```csh
> cd ~/Library/Developer/Xcode/DerivedData/AppfigurateWorkspace-esajjxyazigjunfteipthjfiobut/Build/Products/Release-iphoneos/AppfigurateExample (iOS).app
> strings AppfigurateExample | grep "https://dev.appfigurate.io/list"     // no results
> strings AppfigurateExample | grep "H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ=="     // prints H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==
```

It is best practice to use `ENCRYPTED_STRING` and `ENCRYPTED_STRING_IOS_WATCHOS` to encrypt sensitive information such as server urls (e.g. internal test environments), rather than expose them as plain text.

#### Android

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

Using a combination of BuildConfig.ENCRYPTED and ProGuard guarantees that the plain text of the list item values will not be included in the resulting application binary, only the cipher text. The cipher text can only be decrypted by Appfigurate using the correct private key.

You can verify that the plain text is not included in the **Release** build variant APK or AAB using the macOS strings tool as follows:

> Terminal

```csh
> cd AppfigurateExample/build/outputs/apk/release
> unzip AppfigurateExample-release.apk
> d2j-dex2jar -f classes.dex
> unzip classes-dex2jar.jar
> cd nz/co/electricbolt/appfigurateexample
> strings - ExampleConfiguration.class | grep "https://dev.appfigurate.io/list" // no results
> strings - ExampleConfiguration.class | grep "jm9SM4MEYa4FR...glwMGnpRI4JAQ==" // prints jm9SM4MEYa4FR...glwMGnpRI4JAQ==
```

> The dex2jar tool can be installed using brew.

## Objective-C (iOS, watchOS)

The default value of an encrypted `NSString` is nil. You can change the default value of the property by assigning a new plain text value in an overridden `reset` method.

```objc
@property(strong) NSString* propertyName;
```

This page describes encrypted strings. Appfigurate also supports [plain textual strings](./Subclassing-APLConfiguration-plain-NSString).

#### Objective-C NSString editable list implementation

`ENCRYPTED_STRING_PROPERTY_LIST_EDIT(propertyName, regex, description, restart, ...)`

The `NSString` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and a regular expression validating input.

> Objective-C example

```objc
@import AppfigurateLibrary;

@interface Configuration : APLConfiguration

@property(nonatomic, strong) NSString* url;

@end

@implementation Configuration

ENCRYPTED_STRING_PROPERTY_LIST_EDIT(url, @"https://[\\w\\.-]+\\.appfigurate.io/.*", @"url", NO, @{
    @"Dev": ENCRYPTED_STRING_IOS_WATCHOS(@"https://dev.appfigurate.io/list",@"H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==",@""JaMa92a122zZs...Mnz23KamnZ0a="), 
    @"Test": ENCRYPTED_STRING_IOS_WATCHOS(@"https://test.appfigurate.io/list",@"PL+UtWB9WHuO7...aX5BdNqEcbmQE=",@"Na1MSadBCaDD...KKANZias199Km=="), 
    @"Prod": ENCRYPTED_STRING_IOS_WATCHOS(@"https://m.appfigurate.io/list",@"IxrJFFUarMg6p...E7OWYOC2uJ1AQ==",@"aZSDIMSaasiaM...8SKS1MMahfpIa=")});
...
```

> Appfigurate UI element example

<img src="Images/EncryptedStringListEdit.png" width="375" height="72"/>

#### Objective-C `ENCRYPTED_STRING` macro

`ENCRYPTED_STRING(plaintext, ciphertext)`

For an iOS app where the `APLConfiguration` subclass has one public key use the `ENCRYPTED_STRING` macro for each list item in the `ENCRYPTED_STRING_PROPERTY_LIST_EDIT`.

The first parameter of the `ENCRYPTED_STRING` macro is the plain text, and will be used by `DEBUG` builds. The second parameter of the `ENCRYPTED_STRING` macro is the cipher text, and will be used by `RELEASE` builds. To generate the cipher text, use the macOS [AppfigurateSE](AppfigurateSE-(String-Encryption-utility)) String Encryption utility or source editor extension for Xcode.

> Objective-C example

```objc
ENCRYPTED_STRING_PROPERTY_LIST_EDIT(url, @"https://[\\w\\.-]+\\.appfigurate.io/.*", @"url", NO, @{
    @"Dev":ENCRYPTED_STRING(@"https://dev.appfigurate.io/list",@"H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ=="), 
    @"Test":ENCRYPTED_STRING(@"https://test.appfigurate.io/list",@"PL+UtWB9WHuO7...aX5BdNqEcbmQE="), 
    @"Prod":ENCRYPTED_STRING(@"https://m.appfigurate.io/list",@"IxrJFFUarMg6p...E7OWYOC2uJ1AQ==")});
```

#### Objective-C `ENCRYPTED_STRING_IOS_WATCHOS` macro

`ENCRYPTED_STRING_IOS_WATCHOS(plaintext, ciphertextIOS, ciphertextWatchOS)`

For an iOS and watchOS app where the `APLConfiguration` subclass has two public keys, use the `ENCRYPTED_STRING_IOS_WATCHOS` macro for each list item in the `ENCRYPTED_STRING_PROPERTY_LIST_EDIT` macro. 

The first parameter of the `ENCRYPTED_STRING` macro is the plain text, and will be used by `DEBUG` builds. The second and third parameters of the `ENCRYPTED_STRING` macro are the cipher text for iOS and watchOS apps, and will be used by `RELEASE` builds. To generate the cipher text, use the macOS [AppfigurateSE](AppfigurateSE-(String-Encryption-utility)) String Encryption utility or source editor extension for Xcode.

> Objective-C example

```objc
ENCRYPTED_STRING_PROPERTY_LIST_EDIT(url, @"https://[\\w\\.-]+\\.appfigurate.io/.*", @"url", NO, @{
    @"Dev": ENCRYPTED_STRING_IOS_WATCHOS(@"https://dev.appfigurate.io/list",@"H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==",@""JaMa92a122zZs...Mnz23KamnZ0a="), 
    @"Test": ENCRYPTED_STRING_IOS_WATCHOS(@"https://test.appfigurate.io/list",@"PL+UtWB9WHuO7...aX5BdNqEcbmQE=",@"Na1MSadBCaDD...KKANZias199Km=="), 
    @"Prod": ENCRYPTED_STRING_IOS_WATCHOS(@"https://m.appfigurate.io/list",@"IxrJFFUarMg6p...E7OWYOC2uJ1AQ==",@"aZSDIMSaasiaM...8SKS1MMahfpIa=")});
```

## Swift (iOS, watchOS)

The default value of an encrypted `String` is nil. You can change the default value of the property by assigning a new plain text value in an overridden `reset` method.

This page describes encrypted strings. Appfigurate also supports [plain textual strings](./Subclassing-APLConfiguration-plain-NSString).

#### Swift String editable list implementation

```swift
@EncryptedStringPropertyListEdit(regex, description, encrypted, restart, values)
var propertyName: String
```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and a regular expression validating input. 

- The `encrypted` parameter of `EncryptedStringPropertyListEdit` must be the result of calling the `ENCRYPTED()` function. e.g. 

 `... description: "url", encrypted: ENCRYPTED(), restart: ...`

> Swift example

```swift
    @EncryptedStringPropertyListEdit(regex: #"https://[\w\.-]+\.appfigurate.io/.*"#, description: "url", encrypted: ENCRYPTED(), restart: false, values: [
        "Dev":ENCRYPTED_STRING_IOS_WATCHOS("https://dev.appfigurate.io/list","H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==","JaMa92a122zZs...Mnz23KamnZ0a="),
        "Test":ENCRYPTED_STRING_IOS_WATCHOS("https://test.appfigurate.io/list","PL+UtWB9WHuO7...aX5BdNqEcbmQE=","Na1MSadBCaDD...KKANZias199Km=="),
        "Prod":ENCRYPTED_STRING_IOS_WATCHOS("https://m.appfigurate.io/list","IxrJFFUarMg6p...E7OWYOC2uJ1AQ==","aZSDIMSaasiaM...8SKS1MMahfpIa=")])
    var url: String
    ...
```

> Appfigurate UI element example

<img src="Images/EncryptedStringListEdit.png" width="375" height="72"/>

#### Swift `ENCRYPTED_STRING` function

`func ENCRYPTED_STRING(_ plaintext: String, _ ciphertext: String) -> String`

For an iOS app where the `APLConfiguration` subclass has one public key use the `ENCRYPTED_STRING` function for each list item in the `@EncryptedStringPropertyListEdit`.

The first parameter of the `ENCRYPTED_STRING` function is the plain text, and will be used by `DEBUG` builds. The second parameter of the `ENCRYPTED_STRING` macro is the cipher text, and will be used by `RELEASE` builds. To generate the cipher text, use the macOS [AppfigurateSE](AppfigurateSE-(String-Encryption-utility)) String Encryption utility or source editor extension for Xcode.

> Swift example

```swift
    @EncryptedStringPropertyListEdit(regex: #"https://[\w\.-]+\.appfigurate.io/.*"#, description: "url", encrypted: ENCRYPTED(), restart: false, values: [
        "Dev":ENCRYPTED_STRING("https://dev.appfigurate.io/list","H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ=="),
        "Test":ENCRYPTED_STRING("https://test.appfigurate.io/list","PL+UtWB9WHuO7...aX5BdNqEcbmQE="),
        "Prod":ENCRYPTED_STRING("https://m.appfigurate.io/list","IxrJFFUarMg6p...E7OWYOC2uJ1AQ==")])
    var url: String
```

#### Swift `ENCRYPTED_STRING_IOS_WATCHOS` function

`func ENCRYPTED_STRING_IOS_WATCHOS(_ plaintext: String, _ ciphertextIOS: String, _ ciphertextWatchOS: String) -> String`

For an iOS and watchOS app where the `APLConfiguration` subclass has two public keys, use the `ENCRYPTED_STRING_IOS_WATCHOS` function for each list item in the `@EncryptedStringPropertyListEdit`. 

The first parameter of the `ENCRYPTED_STRING` function is the plain text, and will be used by `DEBUG` builds. The second and third parameters of the `ENCRYPTED_STRING` function are the cipher text for iOS and watchOS apps, and will be used by `RELEASE` builds. To generate the cipher text, use the macOS [AppfigurateSE](AppfigurateSE-(String-Encryption-utility)) String Encryption utility or source editor extension for Xcode.

> Swift example

```swift
@EncryptedStringPropertyListEdit(regex: #"https://[\w\.-]+\.appfigurate.io/.*"#, description: "url", encrypted: ENCRYPTED(), restart: false, values: [
    "Dev":ENCRYPTED_STRING_IOS_WATCHOS("https://dev.appfigurate.io/list","H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==","JaMa92a122zZs...Mnz23KamnZ0a="),
    "Test":ENCRYPTED_STRING_IOS_WATCHOS("https://test.appfigurate.io/list","PL+UtWB9WHuO7...aX5BdNqEcbmQE=","Na1MSadBCaDD...KKANZias199Km=="),
    "Prod":ENCRYPTED_STRING_IOS_WATCHOS("https://m.appfigurate.io/list","IxrJFFUarMg6p...E7OWYOC2uJ1AQ==","aZSDIMSaasiaM...8SKS1MMahfpIa=")])
var url: String
...
```

#### Swift `ENCRYPTED` function

`func ENCRYPTED() -> Bool`

Used in conjunction with the `@EncryptedStringPropertyListEdit` property wrapper. The `encrypted` parameter of `@EncryptedStringPropertyListEdit` must be the result of calling the `ENCRYPTED()` function. e.g. 

`... description: "url", encrypted: ENCRYPTED(), restart: ...`

The function returns `true` if the calling app has been compiled in RELEASE mode or `false` if the calling app has been compiled in DEBUG mode.

**Warning:** This function will behave incorrectly if the apps build settings `Swift compiler - Code generation ‣ Optimization Level` is set to `Optimize for Size` (-Osize).
The default Swift compiler optimization levels are `No Optimization` for `DEBUG` builds and `Optimize for Speed` -Ospeed for `RELEASE` builds. If you must use -Osize, then implement your own `isEncrypted()` style function as follows:

```swift
func isEncrypted() {
#if DEBUG
	return false
#else
	return true
#end
}
```

Then call your own `isEncrypted()` function instead of the provided `ENCRYPTED()` function e.g.

`... description: "url", encrypted: isEncrypted(), restart: ...`

## Java (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The default value of an encrypted `String` is null. You can change the default value of the property by assigning a new plain text value in an overridden `reset` method.

This page describes encrypted strings. Appfigurate also supports [plain textual strings](./Subclassing-APLConfiguration-plain-NSString).

#### Java `BuildConfig.ENCRYPTED` build constant

In your application's `build.gradle`:

- Add `buildConfigField("boolean", "ENCRYPTED", "false")` to the `android ‣ buildTypes ‣ debug` section.
- Add `buildConfigField("boolean", "ENCRYPTED", "true")` to the `android ‣ buildTypes ‣ release` section.
- Ensure ProGuard runs on a **Release** build variant so that `BuildConfig.ENCRYPTED == false` dead code is stripped from the resulting APK or AAB (this will ensure the plain text values are removed).

e.g.

```gradle
apply plugin: 'com.android.application'

android {
    compileSdkVersion 32
    defaultConfig {
        ...
    }
    buildTypes {
        debug {
            debuggable true
            minifyEnabled false
            zipAlignEnabled false
            buildConfigField("boolean", "ENCRYPTED", "false")
        }
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.debug
            buildConfigField("boolean", "ENCRYPTED", "true")
        }
    }
}
...
```

Once you've modified `build.gradle` and synced the Gradle project, ensure the generated `BuildConfig.java` contains the following for a **Debug** build variant:

`public static final boolean ENCRYPTED = false;`

or the following for a **Release** build variant:

`public static final boolean ENCRYPTED = true;`

To generate the cipher text, use the macOS [AppfigurateSE](AppfigurateSE-(String-Encryption-utility)) String Encryption utility.

#### Java String editable list implementation

```java
@EncryptedStringPropertyListEdit(description, regularExpression, encrypted, restart)
String propertyName;

static Map<String, String> _propertyNameValues = new HashMap<>();

static {
    _propertyNameValues.put("key1", BuildConfig.ENCRYPTED ? "cipher1" : "plain1");
}

public Map<String, String> propertyNameValues() {
    return _propertyNameValues;
}

```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and a regular expression validating input. 

- The `encrypted` parameter of `EncryptedStringPropertyListEdit` must be the result of calling `BuildConfig.ENCRYPTED`. e.g. 

 `... description = "url", encrypted = BuildConfig.ENCRYPTED, restart = ...`

- You must implement a method with the same name as the property, but ending with `Values`. e.g. if your property name is `url`, your method must be named `urlValues`. The method must return a `HashMap<String, String>` of the possible property values.

> Java example

```java
import nz.co.electricbolt.appfiguratelibrary.Configuration;
import nz.co.electricbolt.appfiguratelibrary.annotations.EncryptedStringPropertyListEdit;

public class AppConfiguration extends Configuration {

    @EncryptedStringPropertyListEdit(description: "url", regularExpression = #"https://[\w\.-]+\.appfigurate.io/.*"#, encrypted = 
 BuildConfig.ENCRYPTED, restart = false)
    String url;
    
    static Map<String, String> _urlValues = new HashMap<>();

    static {
        _urlValues("Dev", BuildConfig.ENCRYPTED ? "H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==" : "https://dev.appfigurate.io/list");
        _urlValues("Test", BuildConfig.ENCRYPTED ? "PL+UtWB9WHuO7...aX5BdNqEcbmQE=" : "https://test.appfigurate.io/list");
        _urlValues("Prod", BuildConfig.ENCRYPTED ? "IxrJFFUarMg6p...E7OWYOC2uJ1AQ==" : "https://m.appfigurate.io/list");
    }

    public Map<String, String> urlValues() {
        return _urlValues;
    } 
...
```

> Appfigurate UI element example

<img src="Images/EncryptedStringListEdit.png" width="375" height="72"/>


## Kotlin (Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The default value of an encrypted `String` is null. You can change the default value of the property by assigning a new plain text value in an overridden `reset` method.

This page describes encrypted strings. Appfigurate also supports [plain textual strings](./Subclassing-APLConfiguration-plain-NSString).

To generate the cipher text, use the macOS [AppfigurateSE](AppfigurateSE-(String-Encryption-utility)) String Encryption utility.

#### Kotlin String editable list implementation

```kotlin
@EncryptedStringPropertyListEdit(description, regularExpression, encrypted, restart)
var propertyName: String? = null

companion object {
    var _propertyNameValues: MutableMap<String, String> = HashMap()

    init {
        _propertyNameValues["key1"] = if (BuildConfig.ENCRYPTED) "cipher1" else "plain1"
    }
}

fun propertyNameValues(): Map<String, String> {
    return _propertyNameValues;
}

```

The `String` property can be changed in Appfigurate by allowing the user to select from a predefined list of valid choices. The user can customize the list adding by additional values using a text field and a regular expression validating input. 

- The `encrypted` parameter of `EncryptedStringPropertyListEdit` must be the result of calling `BuildConfig.ENCRYPTED`. e.g. 

 `... description = "url", encrypted = BuildConfig.ENCRYPTED, restart = ...`

- You must implement a method with the same name as the property, but ending with `Values`. e.g. if your property name is `url`, your method must be named `urlValues`. The method must return a `Map<String, String>` of the possible property values.

> Kotlin example

```kotlin
import nz.co.electricbolt.appfiguratelibrary.Configuration
import nz.co.electricbolt.appfiguratelibrary.annotations.EncryptedStringPropertyListEdit

class AppConfiguration : Configuration() {

    @EncryptedStringPropertyListEdit(description = "url", regularExpression = #"https://[\w\.-]+\.appfigurate.io/.*"#, encrypted = 
BuildConfig.ENCRYPTED, restart = false)
    var url: String? = null
    
    companion object {
        var _urlValues: MutableMap<String, String> _urlValues = HashMap()  

        init {
            _urlValues["Dev"] = if (BuildConfig.ENCRYPTED) "H7o9Lgqd4RgMJ...rtJQGh8DiiSAQ==" else "https://dev.appfigurate.io/list"
            _urlValues["Test"] = if (BuildConfig.ENCRYPTED) "PL+UtWB9WHuO7...aX5BdNqEcbmQE=" else "https://test.appfigurate.io/list"
            _urlValues["Prod"] = if (BuildConfig.ENCRYPTED) "IxrJFFUarMg6p...E7OWYOC2uJ1AQ==" else "https://m.appfigurate.io/list"
        }
    }

    fun urlValues(): Map<String, String> {
        return _urlValues
    } 
...
```

> Appfigurate UI element example

<img src="Images/EncryptedStringListEdit.png" width="375" height="72"/>

## Dart (Flutter for iOS, Flutter for Android)

> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

The flutter `APLNativeConfiguration` class defers to the underlying platform `APLConfiguration` (iOS) or `nz.co.electricbolt.appfiguratelibrary.Configuration` (Android) subclass to read property values.

The underlying platform property value can either be a [plain textual string](./Subclassing-APLConfiguration-plain-NSString) or an encrypted string.

#### Dart implementation

```dart
String get propertyName => nativeString('propertyName');
```

> Dart example

```dart
import 'package:appfiguratelibrary/appfiguratelibrary.dart';

public class Configuration extends APLNativeConfiguration {

    String get foregroundColorHex => nativeString('foregroundColorHex');
    ...
```