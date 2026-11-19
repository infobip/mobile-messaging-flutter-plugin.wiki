# How to display messages when app is running in the foreground?

## Using built-in Mirror push notifications

Mobile Messaging SDK can display Mirror push notifications inside the app. Set the message's `inAppStyle` to `MODAL` or `BANNER`; see [Mirror push notifications](Mirror-push-notifications) for details. This is separate from displaying a regular push notification as an operating-system notification banner.

## iOS - Displaying regular push notifications

To display regular push notifications while the iOS app is in the foreground, implement `MMMessageHandlingDelegate` in the native iOS Runner project and return the desired presentation options from `willPresentInForeground(message:notification:withCompletionHandler:)`:

```swift
import Foundation
import UserNotifications
#if canImport(infobip_mobilemessaging)
import infobip_mobilemessaging
#else
import MobileMessaging
#endif

class MyMessageHandlingDelegate: NSObject, MMMessageHandlingDelegate {
    func willPresentInForeground(
        message: MM_MTMessage?,
        notification: UNNotification,
        withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void
    ) {
        completionHandler([.banner, .sound, .badge])
    }
}
```

In `ios/Runner/AppDelegate.swift`, assign the delegate after installing the plugin's application delegate in `application(_:didFinishLaunchingWithOptions:)`:

```swift
MobileMessagingPluginApplicationDelegate.install()
MobileMessaging.messageHandlingDelegate = MyMessageHandlingDelegate()
```

Keep the rest of the Flutter `AppDelegate` implementation, including `GeneratedPluginRegistrant.register(with: self)` and the call to `super`. The `.banner` option requests a foreground banner, while `.sound` and `.badge` enable the corresponding notification effects. Add `.list` if the notification should also appear in Notification Center. Notification permission and the user's iOS notification settings still apply.

For more presentation options and examples, see the [iOS SDK foreground notification guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-display-messages-when-app-is-running-in-the-foreground%3F).

## Android - Enabling foreground notification banners

By default, a regular push notification received while the Android app is in the foreground uses the default notification-bar behavior. To also display it as a heads-up banner on arrival, set `withBannerForegroundNotificationsEnabled` to `true` in `Configuration.androidSettings` before initializing the Flutter plugin:

```dart
import 'package:infobip_mobilemessaging/infobip_mobilemessaging.dart';
import 'package:infobip_mobilemessaging/models/configurations/configuration.dart' as mmconf;

await InfobipMobilemessaging.init(mmconf.Configuration(
  applicationCode: '<Your app code>',
  androidSettings: mmconf.AndroidSettings(
    withBannerForegroundNotificationsEnabled: true,
  ),
));
```

Add this option to your app's existing `AndroidSettings` configuration. It is optional and defaults to `false`. When enabled, the Flutter plugin calls the Android SDK builder's `withBannerForegroundNotifications()` method. The option applies only to Android and does not change notification behavior while the app is in the background.

This applies to regular pushes, including those sent through Flow; the message does not need an `inAppStyle` of `BANNER`. The banner is an Android heads-up notification, so notification permission and the device's notification-channel settings must allow it. Do Not Disturb and other device settings may prevent it from appearing. See [Android 13 notification permission handling](Android-13-Notification-Permission-Handling).

Mirror push presentation is configured separately. Using this option together with a `MODAL` Mirror push displays both the modal and the regular notification banner. See [Mirror push notifications](Mirror-push-notifications) for message-specific presentation options.
