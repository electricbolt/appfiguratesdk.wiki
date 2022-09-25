> :warning: Appfigurate 3 (supporting iOS, watchOS, Android and Flutter) is currently in closed beta. SDK and Documentation is  subject to change.

&nbsp;&nbsp;[Supported property types](#supported-property-types)   
&nbsp;&nbsp;[Slider icon types](#slider-icon-types)   
&nbsp;&nbsp;&nbsp;&nbsp;[Speed](#speed)   
&nbsp;&nbsp;&nbsp;&nbsp;[Capacity](#capacity)   
&nbsp;&nbsp;&nbsp;&nbsp;[Numeric](#numeric)   
&nbsp;&nbsp;&nbsp;&nbsp;[Brightness](#brightness)   
&nbsp;&nbsp;&nbsp;&nbsp;[Volume](#volume)   
&nbsp;&nbsp;[APLConfiguration overrides](#aplconfiguration-overrides-ios-watchos)   
&nbsp;&nbsp;&nbsp;&nbsp;[publicKey method](#publickey-method-mandatory)   
&nbsp;&nbsp;&nbsp;&nbsp;[allowInvalidSignatures method](#allowinvalidsignatures-method-optional-but-recommended)   
&nbsp;&nbsp;&nbsp;&nbsp;[reset method](#reset-method-optional)   
&nbsp;&nbsp;[Mandatory functions](#mandatory-functions-ios-watchos)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLConfigurationClass function](#aplconfigurationclass-function-mandatory)   

## Supported property types

Appfigurate supports the following configurable property types:

Objective-C | Swift | Java | Kotlin | Dart | *
--- | --- | --- | --- | --- | ---
[BOOL](Subclassing-APLConfiguration-BOOL#objective-c-bool-switch-implementation) | [Bool](Subclassing-APLConfiguration-BOOL#swift-bool-switch-implementation) | [boolean](Subclassing-APLConfiguration-BOOL#java-boolean-switch-implementation) | [Boolean](Subclassing-APLConfiguration-BOOL#kotlin-boolean-switch-implementation) | [bool](Subclassing-APLConfiguration-BOOL#dart-bool-implementation) | 
[NSInteger](Subclassing-APLConfiguration-NSInteger#objective-c-nsinteger-slider-implementation) | [Int](Subclassing-APLConfiguration-NSInteger#swift-int-slider-implementation) | [int](Subclassing-APLConfiguration-NSInteger#java-int-slider-implementation) | [Int](Subclassing-APLConfiguration-NSInteger#kotlin-int-slider-implementation) | [int](Subclassing-APLConfiguration-NSInteger#dart-int-implementation) | 
[float](Subclassing-APLConfiguration-float#objective-c-Float-slider-implementation) | [Float](Subclassing-APLConfiguration-float#swift-float-slider-implementation) | [float](Subclassing-APLConfiguration-float#java-float-slider-implementation) | [Float](Subclassing-APLConfiguration-float#kotlin-float-slider-implementation) | [double](Subclassing-APLConfiguration-float#dart-implementation) | 
[double](Subclassing-APLConfiguration-double#objective-c-double-slider-implementation) | [Double](Subclassing-APLConfiguration-double#swift-double-slider-implementation) | [double](Subclassing-APLConfiguration-double#java-double-slider-implementation) | [Double](Subclassing-APLConfiguration-double#kotlin-double-slider-implementation) | [double](Subclassing-APLConfiguration-float#dart-implementation) | 
[NSString](Subclassing-APLConfiguration-plain-NSString#objective-c-nsstring-editable-implementation) | [String](Subclassing-APLConfiguration-plain-NSString#swift-string-editable-implementation) | [String](Subclassing-APLConfiguration-plain-NSString#java-string-editable-implementation) | [String](Subclassing-APLConfiguration-plain-NSString#kotlin-string-editable-implementation) | [String](Subclassing-APLConfiguration-plain-NSString#dart-implementation) | **Plain text strings**
[NSString](Subclassing-APLConfiguration-encrypted-NSString#objective-c-nsstring-editable-list-implementation) |[NSString](Subclassing-APLConfiguration-encrypted-NSString#swift-string-editable-list-implementation) | [String](Subclassing-APLConfiguration-encrypted-NSString#java-string-editable-list-implementation) | [String](Subclassing-APLConfiguration-encrypted-NSString#kotlin-string-editable-list-implementation) | [String](Subclassing-APLConfiguration-encrypted-NSString#dart-implementation) | **Encrypted text strings**

## Slider icon types

### Speed

Tortise (minimum) and Hare (maximum) images

Objective-C | Swift | Java | Kotlin | Dart
--- | --- | --- | --- | ---
APLIconSliderSpeed | .speed | IconSlider.IconSliderSpeed | IconSlider.IconSliderSpeed | n/a

<img src="Images/slow.png" width="26" height="13"/> ... <img src="Images/fast.png" width="19" height="17"/>

### Capacity

Battery empty (minimum) and Battery full (maximum) images

Objective-C | Swift | Java | Kotlin | Dart
--- | --- | --- | --- | ---
APLIconSliderCapacity | .capacity | IconSlider.IconSliderCapacity | IconSlider.IconSliderCapacity | n/a

<img src="Images/LowBattery.png" width="17" height="10"/> ... <img src="Images/FullBattery.png" width="17" height="10"/>

### Numeric

0 (minimum) and 1 (maximum) images

Objective-C | Swift | Java | Kotlin | Dart
--- | --- | --- | --- | ---
APLIconSliderNumeric | .numeric | IconSlider.IconSliderNumeric | IconSlider.IconSliderNumeric | n/a

<img src="Images/Zero.png" width="17" height="17"/> ... <img src="Images/One.png" width="17" height="17"/>

### Brightness

Dim (minimum) and Bright (maximum) images

Objective-C | Swift | Java | Kotlin | Dart
--- | --- | --- | --- | ---
APLIconSliderBrightness | .brightness | IconSlider.IconSliderBrightness | IconSlider.IconSliderBrightness | n/a

<img src="Images/Dim.png" width="17" height="17"/> ... <img src="Images/Bright.png" width="17" height="17"/>

### Volume

Low volume (minimum) and High volume (maximum) images

Objective-C | Swift | Java | Kotlin | Dart
--- | --- | --- | --- | ---
APLIconSliderVolume | .volume | IconSlider.IconSliderVolume | IconSlider.IconSliderVolume | n/a

<img src="Images/Quiet.png" width="12" height="17"/> ... <img src="Images/Loud.png" width="17" height="17"/>

## APLConfiguration overrides (iOS, watchOS, Android)

### publicKey method (mandatory)

> Objective-C (iOS, watchOS)

```objc
- (NSString* _Nonnull) publicKey
```

> Swift (iOS, watchOS)

```swift
override func publicKey() -> String
```

> Java (Android)

```java
@override
public String publicKey()
```

> Kotlin (Android)

```kotlin
override fun publicKey(): String
```

Override the `publicKey` method to return the public key for this app.
The Appfigurate app can export the correct public key for the app by:

1. Tap `≡ <your app name here>`.
2. Tap `Output implementation file` under your chosen language library integration section.
3. Choose your output method.
4. Copy and paste the publicKey method into your `APLConfiguration` subclass (iOS, watchOS) or `nz.co.electricbolt.appfiguratelibrary.Configuration` subclass (Android) implementation. If you have both an iOS app and a watchOS app then you will need to return the correct public key from the method as in the following examples:

> Objective-C example

```objc
- (NSString*) publicKey {
#if TARGET_OS_IOS
    // 41 36 87 71 0D 05
    return @"-----BEGIN PUBLIC KEY-----\n" \
        "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA4TZnKfGeXttN7Rr3eiAZ\n" \
        "PMEPsZvbo7lgIpMh6OjgBsoqkJJP0yXXLtpqsBCv8vm7RYqCn5+yfkiCQiXvkJBz\n" \
        "FSKmLF9EPR9l1H+32Id82dDuseD70D66puPUHjciEgmU18DpW2NVvTAykMwTEsiR\n" \
        "0h/ExBEhUe75qtwlVno8cMFbEfVtiGbKECvWIr122ED71T0Jt2Bcxqx1a7c1hPIV\n" \
        "RwLxIfWfE0+2rB9nJVPBgsTVPywibDvjio82FousyMDmvkAbMq5iyuyvJ0+5bATz\n" \
        "o12GEt5lSiQlCMzfmkWYBROMDCh27qGFVVo1XAUCVsMfsW9n4iQcoLAdUp/LI3B3\n" \
        "ywIDAQAB\n" \
        "-----END PUBLIC KEY-----\n";
#elif TARGET_OS_WATCH
    // 0C 96 66 39 0C 04
    return @"-----BEGIN PUBLIC KEY-----\n" \
        "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArxgy6NU0IsJxLSZqcZzJ\n" \
        "pcUpdYEyPSWsrwryiMq5evIZQ86xOmj9q4VEUOTr+rgg/Pu7BaNQ8NedvU4nWhVB\n" \
        "OYe84zMjofzFMj0XNoFiCf7lAKaRfy/mzC+BCPWCtau5PQqkTmANjO2fZwuHsk+4\n" \
        "cr1IIvjm0vSMfCdrPoydG8sl1KwgWzXvaKkMKkWmT+Ss2HxewFShgzeoqeJOoZ2M\n" \
        "7c16q8k+yL7kwhq8a+p0iF6yVVUI3263KbGHCU5eG/4JT2sFzt7yBy7Rqj1l62PZ\n" \
        "R0TjFxVFB+NTjeKPady/bFl2ZroGITchWJ/hTGkkUKZYu1t6xhOTxNiKq6/FNqzR\n" \
        "QQIDAQAB\n" \
        "-----END PUBLIC KEY-----\n";
#endif
}
```

> Swift example

```swift
override func publicKey() -> String {
#if os(iOS)
    // 41 36 87 71 0D 05
    return "-----BEGIN PUBLIC KEY-----\n" +
        "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA4TZnKfGeXttN7Rr3eiAZ\n" +
        "PMEPsZvbo7lgIpMh6OjgBsoqkJJP0yXXLtpqsBCv8vm7RYqCn5+yfkiCQiXvkJBz\n" +
        "FSKmLF9EPR9l1H+32Id82dDuseD70D66puPUHjciEgmU18DpW2NVvTAykMwTEsiR\n" +
        "0h/ExBEhUe75qtwlVno8cMFbEfVtiGbKECvWIr122ED71T0Jt2Bcxqx1a7c1hPIV\n" +
        "RwLxIfWfE0+2rB9nJVPBgsTVPywibDvjio82FousyMDmvkAbMq5iyuyvJ0+5bATz\n" +
        "o12GEt5lSiQlCMzfmkWYBROMDCh27qGFVVo1XAUCVsMfsW9n4iQcoLAdUp/LI3B3\n" +
        "ywIDAQAB\n" +
        "-----END PUBLIC KEY-----\n"
#elseif os(watchOS)
    // 0C 96 66 39 0C 04
    return "-----BEGIN PUBLIC KEY-----\n" +
        "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArxgy6NU0IsJxLSZqcZzJ\n" +
        "pcUpdYEyPSWsrwryiMq5evIZQ86xOmj9q4VEUOTr+rgg/Pu7BaNQ8NedvU4nWhVB\n" +
        "OYe84zMjofzFMj0XNoFiCf7lAKaRfy/mzC+BCPWCtau5PQqkTmANjO2fZwuHsk+4\n" +
        "cr1IIvjm0vSMfCdrPoydG8sl1KwgWzXvaKkMKkWmT+Ss2HxewFShgzeoqeJOoZ2M\n" +
        "7c16q8k+yL7kwhq8a+p0iF6yVVUI3263KbGHCU5eG/4JT2sFzt7yBy7Rqj1l62PZ\n" +
        "R0TjFxVFB+NTjeKPady/bFl2ZroGITchWJ/hTGkkUKZYu1t6xhOTxNiKq6/FNqzR\n" +
        "QQIDAQAB\n" +
        "-----END PUBLIC KEY-----\n"
#endif
}
```

> Java example

```java
@Override
public String publicKey() {
    // 41 36 87 71 0D 05
    return "-----BEGIN PUBLIC KEY-----\n"
      + "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA4TZnKfGeXttN7Rr3eiAZ\n"
      + "PMEPsZvbo7lgIpMh6OjgBsoqkJJP0yXXLtpqsBCv8vm7RYqCn5+yfkiCQiXvkJBz\n"
      + "FSKmLF9EPR9l1H+32Id82dDuseD70D66puPUHjciEgmU18DpW2NVvTAykMwTEsiR\n"
      + "0h/ExBEhUe75qtwlVno8cMFbEfVtiGbKECvWIr122ED71T0Jt2Bcxqx1a7c1hPIV\n"
      + "RwLxIfWfE0+2rB9nJVPBgsTVPywibDvjio82FousyMDmvkAbMq5iyuyvJ0+5bATz\n"
      + "o12GEt5lSiQlCMzfmkWYBROMDCh27qGFVVo1XAUCVsMfsW9n4iQcoLAdUp/LI3B3\n"
      + "ywIDAQAB\n"
      + "-----END PUBLIC KEY-----\n";
}
```

> Kotlin example

```kotlin
override fun publicKey(): String {
    // 41 36 87 71 0D 05
    return """
        -----BEGIN PUBLIC KEY-----
        MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA4TZnKfGeXttN7Rr3eiAZ
        PMEPsZvbo7lgIpMh6OjgBsoqkJJP0yXXLtpqsBCv8vm7RYqCn5+yfkiCQiXvkJBz
        FSKmLF9EPR9l1H+32Id82dDuseD70D66puPUHjciEgmU18DpW2NVvTAykMwTEsiR
        0h/ExBEhUe75qtwlVno8cMFbEfVtiGbKECvWIr122ED71T0Jt2Bcxqx1a7c1hPIV
        RwLxIfWfE0+2rB9nJVPBgsTVPywibDvjio82FousyMDmvkAbMq5iyuyvJ0+5bATz
        o12GEt5lSiQlCMzfmkWYBROMDCh27qGFVVo1XAUCVsMfsW9n4iQcoLAdUp/LI3B3
        ywIDAQAB
        -----END PUBLIC KEY-----
        """.trimIndent()
}
```

### allowInvalidSignatures method (optional but recommended)

> Objective-C

```objc
- (BOOL) allowInvalidSignatures
```

> Swift

```
override func allowInvalidSignatures() -> Bool
```

> Java

```java
@Override
public boolean allowInvalidSignatures()
```

> Kotlin

```kotlin
override fun allowInvalidSignatures(): Boolean
```

Override if required. Return `YES/true` if invalid digital signatures are allowed to apply configuration, or `NO/false` if only correct digital signatures are acceptable.

**It is best practice to make release builds only allow correct digital signatures.**

The *default* implementation of `allowInvalidSignatures` is as follows:

- **iOS/watchOS Simulator**: always returns `YES/true`.
- **iOS/watchOS Device**: returns `YES/true` if the embedded entitlements file has `get-task-allow = true`, otherwise returns `NO/false`. (Release builds distributed through the App Store, Testflight, Ad Hoc or Enterprise will have `get-task-allow = false`).
- **Android**: returns `true` if a debugger is allowed to attach to the application (the AndroidManifest.xml's `android:debuggable` is `true`) otherwise `false`.

> Objective-C example

```
- (BOOL) allowInvalidSignatures {
#if DEBUG
    return YES;
#else
    return NO;
#endif
}
```

> Swift example

Unlike Objective-C, Swift doesn't have a DEBUG active compilation condition by default, instead we use the provided `ENCRYPTED()` function. Ensure you negate the logic as follows:

```swift
override func allowInvalidSignatures() -> Bool {
    return !ENCRYPTED()
}
```

> Java example

Learn how to add custom [BuildConfig](https://github.com/electricbolt/appfiguratesdk/wiki/Subclassing-APLConfiguration-encrypted-NSString#java-buildconfigencrypted-build-constant) constant to your app.

```java
@Override
public boolean allowInvalidSignatures() {
    return BuildConfig.DEBUG;
}
```

> Kotlin example

Learn how to add custom [BuildConfig](https://github.com/electricbolt/appfiguratesdk/wiki/Subclassing-APLConfiguration-encrypted-NSString#java-buildconfigencrypted-build-constant) constant to your app.

```kotlin
override fun allowInvalidSignatures(): Boolean {
    return BuildConfig.DEBUG
}
```

### reset method (optional)

> Objective-C

```objc
- (void) reset
```

> Swift

```swift
override func reset()
```

> Java

```java
@Override
public void reset()
```

> Kotlin

```kotlin
override fun reset()
```

Override if required to change the default values of the configuration object. You must ensure the default values meet minimum/maximum, list or regex value specifications for the property type.

> Objective-C example

```objc
- (void) reset
    self.decibelLimit = 5.1;
    self.foregroundColorHex = @"fa3bcc";
}
```

> Swift example

```swift
override func reset()
    decibelLimit = 5.1
    foregroundColorHex = "fa3bcc"
}
```

> Java example

```java
@Override
public void reset() {
    decibelLimit = 5.1;
    foregroundColorHex = "fa3bcc";
}
```

> Kotlin example

```kotlin
override fun reset() {
    super.reset()
    decibelLimit = 5.1
    foregroundColorHex = "fa3bcc"
}
```

## Mandatory functions (iOS, watchOS)

The C `APLConfigurationClass` function must be implemented in your app otherwise a linker error will be issued. The recommended place to implement is at the bottom of your `APLConfiguration` subclass.

### APLConfigurationClass function (mandatory)

> Objective-C

```objc
Class _Nonnull APLConfigurationClass(void)
```

> Swift

```swift
@_cdecl("APLConfigurationClass")
func APLConfigurationClass() -> AnyClass
```

Implement the C `APLConfigurationClass` function to return your `APLConfiguration` subclass for this app.

> Objective-C example

```objc
Class APLConfigurationClass() {
    return [ExampleConfiguration class];
}
```

> Swift example

```swift
@_cdecl("APLConfigurationClass")
func APLConfigurationClass() -> AnyClass {
    return ExampleConfiguration.self
}
```