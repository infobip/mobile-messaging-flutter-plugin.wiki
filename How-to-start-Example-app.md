For Mobile Messaging Plugin we've provided an [Example app](https://github.com/infobip/mobile-messaging-flutter-plugin/tree/main/example), which can be easily setup and started with your credentials.

# How to run example application

## Prepare application configuration in portal

As the first step, you will need to have a [Mobile Messaging application profile](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-and-enable-a-mobile-application-profile) set up in [Infobip Portal](https://portal.infobip.com/push/applications) for your account. If you already have it, then you can skip this section, otherwise:

1. [Create new application](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-profile-create-and-enable-a-mobile-application-profile) on Infobip portal.
2. Navigate to your Application where you will get the `application code`.

### Android
1. Prepare your [Firebase Cloud Messaging](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging-(FCM-HTTP-v1-API)) to get `google-services.json` file and Private Key JSON file.
2. Mark the "Available on Android" checkbox in your application profile.
3. Upload previously obtained Google Private Key JSON file.

    <img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/fcmapiv1/UploadPrivateKeyJson.png" alt="CUP Settings Android"/>

### iOS
1. Prepare your App ID, provisioning profiles and APNs certificate ([APNs Certificate Guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/APNs-Certificate-guide)).
2. Mark the "Available on iOS" checkbox in your application profile.
3. Click on "UPLOAD" under "APNS Certificates" and locate the .p12 certificate you exported from your Keychain earlier.

    <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/CUPCertificate.png?raw=true" alt="CUP Settings iOS"/>

## Run example application

1. Clone plugin repository and navigate to the project folder.
2. Run `flutter pub get` to install dependencies.
3. Provide your `application code` from previous step in `/example/lib/main.dart` file:
```dart
await InfobipMobilemessaging.init(
  Configuration(
    applicationCode: 'Your Application Code',
```

### Android

1. Uncomment `apply plugin: 'com.google.gms.google-services'` at the end of your `example/android/app/build.gradle` in order to apply [Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin).
2. Add `google-services.json` you obtained in previous step to the `example/android/app` folder as described in <a href="https://firebase.google.com/docs/android/setup#add-config-file" target="_blank">`Firebase documentation`</a>.

> **Warning**
> The `google-services.json` file must match the **application ID** configured in `example/android/app/build.gradle` (the `applicationId` field). If you change the application ID, you need to download a new `google-services.json` from the [Firebase Console](https://console.firebase.google.com/) that matches the updated package name.

### iOS

1. From the `example` directory, use Flutter 3.44 or newer and run:
   ```bash
   flutter config --enable-swift-package-manager
   flutter pub get
   flutter run # or flutter run -d <device-id> to target a specific device
   ```
2. To build from Xcode, first run `flutter build ios --config-only`, then open `example/ios/Runner.xcodeproj`. For a physical device, set the development team on both Runner and the bundled Notification Service Extension.
3. To test push delivery, configure a valid application code and [the Notification Service Extension and App Group](Delivery-improvements-and-rich-content-notifications).

> **Warning**
> Before running the example app on iOS, make sure:
> - The **bundle ID** (set under `PRODUCT_BUNDLE_IDENTIFIER` in Xcode build settings) matches the one registered in your [Apple Developer Portal](https://developer.apple.com/account/resources/identifiers/list) and is associated with your signing certificate and provisioning profile.
> - The **App Group ID** (configured in `Runner/Runner.entitlements`, `MobileMessagingNotificationServiceExtension.entitlements`, and `Runner/Info.plist` under the `com.mobilemessaging.app_group` key) is registered in the Apple Developer Portal and is added to both your main app's App ID and the Notification Service Extension's App ID.
> - Your provisioning profiles include the App Group capability for both targets.
>
> If any of these are misaligned, the build, signing, or message delivery will fail.

![](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/images/xCodeExampleSigning.png)

### Running In-app chat example

Within the example application we offer chat for testing all available In-app chat features first-hand, and for comparing its source code with yours, in case you are facing any issue in your implementation.

In order to test the In-app chat in example application follow instructions in In-app chat [Intro](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/In-app-chat#intro).

Our In-app chat has different list of options, from the basic ways of presenting the In-app chat, to not forgetting the change of language for the UI, multiple threads feature, etc. We invite you to play with it and discover everything Livechat has to offer.

### Running In-app chat example with WebRTC calls

Within the example application we offer chat with calls for testing all calls features first-hand, and for comparing its source code with yours, in case you are facing any issue in
your implementation.

In order to test the In-app chat with calls in example application follow instructions in [WebRTC Calls and UI](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/webrtc-calls-and-ui) section.

Our calls UI has different list of options: ability to capture video through both, front and back camera, option to mute and use the speaker, ability to capture and share the screen of your mobile device, option to minimise the call UI in a picture-in-picture mode, and more. We invite you to
play with it and discover everything Livechat calls have to offer.