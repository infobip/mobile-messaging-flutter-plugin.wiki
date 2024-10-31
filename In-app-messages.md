* [Intro](#intro)
* [In-App messages](#in-app-messages)
    * [Enabling In-App messages](#enabling-in-app-messages)
    * [Android](#android)
    * [iOS](#ios)

# Intro
In-App messages are a type of communication tool with mobile users that includes banners, pop-ups and other formats that appear on screen of mobile applications while users are interacting with it.
[Read more documentation](https://www.infobip.com/docs/mobile-app-messaging/send-in-app-message)

> ### Notice
> Previously known as `Full-featured In-App notifications`.

## In-App messages

Feature is available from [4.0.0](https://github.com/infobip/mobile-messaging-flutter-plugin/releases/tag/4.0.0) version.

### Enabling In-App messages

In-App messages are disabled by default. When disabled, the `MMNotificationMessageReceived` event will still be triggered, but the In-App won't be processed nor displayed within WebView.

> ### Notice
> Enabling this feature also enables JavaScript execution on the webView for the feature proper work.

To set up In-App messages for the [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin) plugin, add `fullFeaturedInAppsEnabled: true` into your configuration:
```dart
await InfobipMobilemessaging.init(mmconfiguration.Configuration(
  ...
  fullFeaturedInAppsEnabled: false,
  ...
  ));
``` 

### Android

For more information about In-App messages on Android platform, please refer to [Android SDK In-App messages documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-messages)

### iOS

For more information about In-App messages on iOS platform, please refer to [iOS SDK In-App messages documentation](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-messages)
