For Mobile Messaging Plugin we've provided an [Example app](https://github.com/infobip/mobile-messaging-flutter-plugin/tree/main/example), which can be easily setup and started with your credentials:
1. Clone plugin repository and navigate to the project folder
2. Run `flutter pub get` to install dependencies
3. Provide your [application code](https://www.infobip.com/docs/mobile-app-messaging/create-mobile-application-profile) in `/example/lib/main.dart` file:
```dart
await InfobipMobilemessaging.init(
  Configuration(
    applicationCode: "Your Application Code",
```

## Android setup

 1. Uncomment `apply plugin: 'com.google.gms.google-services'` at the end of your `android/app/build.gradle` in order to apply [Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin)
 2. Setup Firebase for your project if it's not configured yet and add Firebase configuration file (google-services.json) to the app as described in <a href="https://firebase.google.com/docs/android/setup#add-config-file" target="_blank">`Firebase documentation`</a>. Usually it needs to be added into `android/app` folder.

## iOS setup

To complete setup for iOS you need to open install Cocoapod dependencies - run `cd Example/ios` & `pod update` to install them. Then open the project in the XCode and select your development team for signing the app for `Example` target: 

![](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/images/xCodeExampleSigning.png)