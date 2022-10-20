For Mobile Messaging Plugin we've provided an Example app, which can be easily setup and started with your credentials:
1. Clone plugin repository and navigate to the project folder
2. Run `flutter pub get` to install dependencies
3. Provide your [application code](https://www.infobip.com/docs/mobile-app-messaging/create-mobile-application-profile) in `/example/lib/main.dart` file:
```dart
 await InfobipMobilemessaging.init(Configuration(
        applicationCode: "Your Application Code",
```

## Android setup

Obtain [Firebase Sender ID](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging) and provide it in `/example/lib/main.dart`:

```dart
 await InfobipMobilemessaging.init(Configuration(
        ...
        androidSettings: AndroidSettings(firebaseSenderId: "Your Firebase Sender ID"),
```

and `/example/android/app/src/main/res/values/strings.xml` file: 
```xml
<resources>
    ...
    <string name="google_app_id">Your Firebase Sender ID</string>
</resources>
```

## iOS setup

To complete setup for iOS you need to open install Cocoapod dependencies - run `cd Example/ios` & `pod update` to install them. Then open the project in the XCode and select your development team for signing the app for `Example` target: 

![](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/images/xCodeExampleSigning.png)