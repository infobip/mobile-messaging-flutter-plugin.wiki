**Find more info about Voice/Video Calls and WebRTC features in [Infobip docs](https://www.infobip.com/docs/voice-and-video).**

- [Intro](#intro)
- [Quick start guide Android](#quick-start-guide-android)
- [Quick start guide iOS](#quick-start-guide-ios)
- [Configuration setup](#configuration-setup)
- [Enabling and disabling calls](#enabling-and-disabling-calls)
- [Important iOS notes](#important-ios-notes)
- [Android notes](#android-notes)

# Intro

WebRTCUI is an easy to use, plug-and-play component, that allows you to connect to [Infobip RTC](https://www.infobip.com/docs/voice-and-video/webrtc) by just invoking one single method. This assumes, though, that the initial setups of [Mobile Push Notifications](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/README.md) and the [Infobip RTC](https://www.infobip.com/docs/voice-and-video/webrtc#set-up-web-and-in-app-calls) exists in both, your account and your mobile app profile.

WebRTCUI takes care of everything: the registration of your device (in order to receive and trigger calls), the handle of the calls themselves, and offers you a powerful user interface with all the features your customer may need: ability to capture video through both, front and back camera, option to mute and use the speaker, ability to capture and share the screen of your mobile device, option to minimise the call UI in a picture-in-picture mode, and more.


# Quick start guide Android

1. Make sure you have [setup Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/README.md) and that you are able to successfully receive push registration ids (the console debug logs will give you a hint about it).

2. In your application `android/build.gradle` add following boolean flag: 

```groovy
buildscript {
   ext {
      withWebRTCUI = true
   }
}
```
See [`Example/android/build.gradle`](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/android/build.gradle).

> ### Notice
> For plugin version 6.0.0 onward and Plugin DSL approach, add to your app's `gradle.properties`:
> ```groovy
> withWebRTCUI=true
> ```

# Quick start guide iOS

1. Make sure you have [setup the core of Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/README.md) and that you are able to successfully receive push registration Ids (the console debug logs will give you a hint about it). 

2. Enable, in your Xcode target, under "Signing & Capabilities", the background modes: "Voice over IP", "Background fetch" and "Remote notifications".
    
<img width="364" alt="backgroundModes" src="https://user-images.githubusercontent.com/11720218/205301005-7e8e69ec-f550-4a1e-a3f9-18b2ad5ae40c.png">

3. Then, you will need to add few lines in your `Podfile`. The first is to declare, within the definition of your Pod Target, a variable called `WebRTCUIEnabled`, needed for downloading the required dependencies when triggering pod install (or pod update):
    ```javascript
    $WebRTCUIEnabled = true
    ```
The second change, as important, is to set a preprocessor macro/flag for all your pod targets, as seen below: 

```javascript
if (target.name&.eql?('infobip_mobilemessaging'))
      target.build_configurations.each do |config|
        config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] = '$(inherited) COCOAPODS=1 WEBRTCUI_ENABLED=1'
        config.build_settings['OTHER_SWIFT_FLAGS'] = '$(inherited) -D WEBRTCUI_ENABLED'
      end
end
```

We offer, within the app in `Example/ios`, a podfile example with all the needed changes in the proper place, as guidance.

# Configuration Setup

In a similar manner as MobileMessaging requires from you to set the `applicationCode` in the configuration, WebRTCUI requires a WebRTC Push `configurationId`. You need to define your setup through our REST API as described below:

1. Create your WebRTC application entity with our [Platform API](https://www.infobip.com/docs/api/platform/application-entity/create-application). Some comments:
   * Both the `applicationName` and the `applicationId` are entirely up to you, so choose values that you will be able to recognise in the future (for example, a name to identify mobile apps, or customers). The only requirement for the values (that can be equal) is for them to be URL encodable. Also note that two WebRTC applications cannot have the same name and ID.
   * Remember/copy the `applicationId` that you defined, as it will be needed in the next step.

2. Create your WebRTC Push configuration with the [dedicated Rest API](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc/save-push-configuration). Some explanation on the body parameters:
   * The `applicationId` needs to match the value you defined in the previous point. There is a pairing of 1 `applicationId` to 1 `configurationId`, so be careful when doing a POST over this API as you may overwrite existing values unknowingly.
      * iOS only:
         * `apnsCertificatePassword` is entirely optional, though it is recommended as it increases the security (e.g., if your Infobip credentials are compromised, the certificate's credentials won't be).
         * `apnsCertificateFileName` is for you to recognise the configuration in the future (for example, you can define it as _mySandboxCert.p12_ or _myProdCert.p12_, depending on your APNS certificate). This certificate filename has no other function but readability; it doesn't need to match your actual filename.
         * `apnsCertificateFileContent` is the string base64 value of your p12 certificate. There are many ways to convert from p12 to base64 formats, but one easy way on Mac OS, that would read your p12 file in the desktop, and write the base64 in a text file also in desktop, is:
          ```swift
            cat ~/Desktop/mySandboxCert.p12 | base64 > ~/Desktop/myCertTextfile
          ``` 
      * Android only:
         * `fcmServerKey` you can obtain your Firebase Cloud Messaging server key by this [guide](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging).

3. Copy the `configurationId` you received in the steps above into your code, as seen here:

    ```dart
    Configuration(
        applicationCode: 'Your application code',
        iosSettings: IOSSettings(
            notificationTypes: ["alert", "badge", "sound"],
            forceCleanup: false,
            logging: true,
            withoutRegisteringForRemoteNotifications: false
        ),
        webRTCUI: WebRTCUI(
          configurationId: 'Your WebRTC Push configuration id'
        )
    ));
    ```

# Enabling and disabling calls

Once you are done with the quick start guide above, and have copied the `configurationId`, you are ready to enable calls. 

This can be achieved in two ways, depending on your use case:
* For LiveChat/InAppChat related calls, use the `InfobipMobilemessaging.enableChatCalls()` method.
* Otherwise, use the `InfobipMobilemessaging.enableCalls()` method. For this case, you'll have to control the identity of the calls on your own (either a UUID provided by you, or the push registration ID.

```dart
import 'package:infobip_mobilemessaging/infobip_mobilemessaging.dart';

await InfobipMobilemessaging.enableChatCalls(); // .enableCalls("your identity");
```

And in a similar manner, you can unsubscribe from incoming calls with the `InfobipMobilemessaging.disableCalls()` method:

```dart
import 'package:infobip_mobilemessaging/infobip_mobilemessaging.dart';

await InfobipMobilemessaging.disableCalls();
```

And if your user logs in again, you can call `InfobipMobilemessaging.enableCalls()` whenever you need. But keep in mind, due to the asynchronous nature of WebRTC events, there could be up to half a minute latency until the methods above take effect. 

# Important iOS notes

While WebRTCUI is plug-and-play, there are few things you should handle in your app before it is submitted to the Apple Store, in order to avoid problems:

1. Do not forget to define the permissions in your app plist, and with localised descriptions if possible, for `Privacy - Microphone` and `Privacy - Camera`, as they are needed for audio and video calls.

2. WebRTC is not allowed in the People's Republic of China. Offering it risks an Apple Store rejection. If you are releasing World wide or in that territory, you need to add, in your app release notes in AppStoreConnect, a text similar to: "In this version and onwards, we do not use CallKit features for users in China. We detect the user's region using NSLocale". Our WebRTCUI already checks the region and disable its functionality for you.

3. Currently, WebRTCUI is oriented to calls with Infobip Conversation's agents; P2P calls and channel specific call types are not yet supported (though you can still manually integrate them with [Infobip RTC SDK](https://github.com/infobip/infobip-rtc-ios)).

4. On iOS, the ringing sounds may last only few seconds, then it becomes quiet or decreases its volume, even if the user did not hang up. This is because of an iPhone feature called _Attention Aware_, under _Face ID & Passcode_ settings, in which the phone detects a user's face and silent the ringing. User needs to manually disable the feature in iOS Settings so this behaviour stops.

5. If even after all the quick start guide and following the examples provided you are not receiving a call, there is a wide range of reasons for the ringing not happening. Please consider the following:
- Your APNS certificate may not be the same in your Mobile Push App profile and the WebRTC App in Customer profile Portal, or your certificates are expired, or do not match the enviroment you are using (sandboxing vs production). You will need to recheck your setup in Apple Developer/App Profiles, Xcode and Costumer Portal.
- The device may have "Do not disturb" mode enabled. Calls will not be received in this scenario as the user volutarily excluded them.
- You app did not handled push registration properly, or someone in your team with management access in Infobip's Customer Portal changed something it should have not changed. As registrations rely on a valid installation data, this problems are usually (only) fixable by uninstalling/reinstalling the app.
- Something else is wrong. Usually, an error explaining the reason in the console should be enough to find the root cause. The logs, and comparing your own app with the [Chat Example project](https://github.com/infobip/mobile-messaging-flutter-plugin/tree/main/example), should be enough. It not, please [contact support](https://www.infobip.com/contact) for further help.

# Android notes

## Requirements

- Android Studio
- Supported API Levels: 21 (Android 5.0 - Lollipop) - 33 (Android 13.0 - Tiramisu)
- <a href="https://developer.android.com/jetpack/androidx/migrate" target="_blank">AndroidX</a>
- WebRTCUI library source and target compatibility is set to Java 8.

## Permissions

WebRTCUI library declares following [`dangerous`](https://developer.android.com/guide/topics/permissions/overview#runtime) permissions:
- [`RECORD_AUDIO`](https://developer.android.com/reference/android/Manifest.permission#RECORD_AUDIO)
- [`CAMERA`](https://developer.android.com/reference/android/Manifest.permission#CAMERA)
- [`POST_NOTIFICATIONS`](https://developer.android.com/reference/android/Manifest.permission#POST_NOTIFICATIONS)

Runtime check and request for dangerous permissions is handled by library UI components.

There are also another `normal` permissions declared in library:
- [`WAKE_LOCK`](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK)
- [`FOREGROUND_SERVICE`](https://developer.android.com/reference/android/Manifest.permission#FOREGROUND_SERVICE)
- [`VIBRATE`](https://developer.android.com/reference/android/Manifest.permission#VIBRATE)
- [`USE_FULL_SCREEN_INTENT`](https://developer.android.com/reference/android/Manifest.permission#USE_FULL_SCREEN_INTENT)
- [`FOREGROUND_SERVICE`](https://developer.android.com/reference/android/Manifest.permission#FOREGROUND_SERVICE)
