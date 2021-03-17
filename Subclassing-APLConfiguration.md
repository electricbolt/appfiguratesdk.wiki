&nbsp;&nbsp;[Supported property types](#supported-property-types)   
&nbsp;&nbsp;[UISlider icon types](#uislider-icon-types)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLIconSliderSpeed](#apliconsliderspeed-speed)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLIconSliderCapacity](#apliconslidercapacity-capacity)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLIconSliderNumeric](#apliconslidernumeric-numeric)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLIconSliderBrightness](#apliconsliderbrightness-brightness)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLIconSliderVolume](#apliconslidervolume-volume)   
&nbsp;&nbsp;[APLConfiguration overrides](#aplconfiguration-overrides)   
&nbsp;&nbsp;&nbsp;&nbsp;[publicKey method](#publickey-method-mandatory)   
&nbsp;&nbsp;&nbsp;&nbsp;[allowInvalidSignatures method](#allowinvalidsignatures-method-optional)   
&nbsp;&nbsp;&nbsp;&nbsp;[reset method](#reset-method-optional)   
&nbsp;&nbsp;&nbsp;&nbsp;[customIdentifier method](#customidentifier-method-optional)   
&nbsp;&nbsp;[Mandatory functions](#mandatory-functions)   
&nbsp;&nbsp;&nbsp;&nbsp;[APLConfigurationClass function](#aplconfigurationclass-function-mandatory)   

## Supported property types

Appfigurate supports the following configurable property types:

Objective-C | Swift | *
--- | --- | ---
[BOOL](Subclassing-APLConfiguration-BOOL#objective-c-bool-switch-implementation) | [Bool](Subclassing-APLConfiguration-BOOL#swift-bool-switch-implementation) |
[NSInteger](Subclassing-APLConfiguration-NSInteger#objective-c-nsinteger-slider-implementation) | [Int](Subclassing-APLConfiguration-NSInteger#swift-int-slider-implementation) | 
[float](Subclassing-APLConfiguration-float#objective-c-Float-slider-implementation) | [Float](Subclassing-APLConfiguration-float#swift-float-slider-implementation) |
[double](Subclassing-APLConfiguration-double#objective-c-double-slider-implementation) | [Double](Subclassing-APLConfiguration-double#swift-double-slider-implementation) |
[NSString](Subclassing-APLConfiguration-plain-NSString#objective-c-nsstring-editable-implementation) | [String](Subclassing-APLConfiguration-plain-NSString#swift-string-editable-implementation) | Plain text strings
[NSString](Subclassing-APLConfiguration-encrypted-NSString#objective-c-nsstring-editable-list-implementation) |[NSString](Subclassing-APLConfiguration-encrypted-NSString#swift-string-editable-list-implementation) | Encrypted text strings

## UISlider icon types

### APLIconSliderSpeed (.speed)

Tortise (minimum) and Hare (maximum) images

<img src="Images/slow.png" width="26" height="13"/> ... <img src="Images/fast.png" width="19" height="17"/>

### APLIconSliderCapacity (.capacity)

Battery empty (minimum) and Battery full (maximum) images

<img src="Images/LowBattery.png" width="17" height="10"/> ... <img src="Images/FullBattery.png" width="17" height="10"/>

### APLIconSliderNumeric (.numeric)

0 (minimum) and 1 (maximum) images

<img src="Images/Zero.png" width="17" height="17"/> ... <img src="Images/One.png" width="17" height="17"/>

### APLIconSliderBrightness (.brightness)

Dim (minimum) and Bright (maximum) images

<img src="Images/Dim.png" width="17" height="17"/> ... <img src="Images/Bright.png" width="17" height="17"/>

### APLIconSliderVolume (.volume)

Low volume (minimum) and High volume (maximum) images

<img src="Images/Quiet.png" width="12" height="17"/> ... <img src="Images/Loud.png" width="17" height="17"/>

## APLConfiguration overrides

### publicKey method (mandatory)

> Objective-C

```objc
- (NSString* _Nonnull) publicKey
```

> Swift

```swift
override func publicKey() -> String
```

Override the `publicKey` method to return the public key for this app.
The Appfigurate app can export the correct public key for the app by:

1. Tap `≡ <your app name here>`.
2. Tap `Output .m implementation file` or `Output Swift file`.
3. Choose your output method.
4. Copy and paste the publicKey method into your `APLConfiguration` subclass implementation. If you have both an iOS app and a watchOS app then you will need to return the correct public key from the method as in the following examples:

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

### allowInvalidSignatures method (optional)

> Objective-C

```objc
- (BOOL) allowInvalidSignatures
```

> Swift

```
override func allowInvalidSignatures() -> Bool
```

Override if required. Return `YES` if invalid signatures are allowed to apply configuration, or `NO` if only a correct signature is acceptable.

It is best practice to make release builds to only allow correct signatures.

The default implementation of `allowInvalidSignatures` is as follows:

- for Simulator builds, always returns `YES`.
- for Device builds, returns `YES` if the embedded entitlements file has `get-task-allow = true`, otherwise returns `NO`. (Release builds distributed through the App Store, Testflight, Ad Hoc or Enterprise will have `get-task-allow = false`).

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

Unlike Objective-C, Swift doesn't have a DEBUG active compilation condition by default, instead we use the provided `ENCRYPTED()` function. Ensure you negate the output as follows:

```swift
override func allowInvalidSignatures() -> Bool {
    return !ENCRYPTED()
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

### customIdentifier method (optional)

> Objective-C

```objc
- (NSString* _Nullable) customIdentifier
```

> Swift

```swift
override func customIdentifier() -> String?
```

Available for iOS apps & app extensions only. watchOS uses the paired device's vendor identifier or custom identifier to target configuration.

By default Appfigurate uses the vendor identifier to target configuration to a specific device. The vendor identifier is the result of:
`[[[UIDevice currentDevice] identifierForVendor] UUIDString]`

Instead of the vendor identifier, you may prefer to use an application 
specific custom identifier that you tie to a specific device. The default 
value of `customIdentifier` is `nil`.

> Objective-C example

```objc
- (NSString*) customIdentifier {
	return myAppRegistration.hardwareIdentity;
}
```

> Swift example

```swift
override func customIdentifier() -> String? {
	return myAppRegistration.hardwareIdentity
}
```

## Mandatory functions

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