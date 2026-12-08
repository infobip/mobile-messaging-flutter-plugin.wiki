* [Changes in documentation](#changes-in-documentation)
* [Migration from `10.x` to `11.0`](#migration-from-10x-to-110)
* [Migration from `10.4.x` to `10.5.x`](#migration-from-104x-to-105x)
* [Migration from `9.10.x` to `10.0`](#migration-from-910x-to-100)
* [Migration from `9.9.x` to `9.10.x`](#migration-from-99x-to-910x)
* [Migration from `9.8.x` to `9.9.x`](#migration-from-98x-to-99x)
* [Migration from `9.6.x` to `9.7.x`](#migration-from-96x-to-97x)
* [Migration from `9.3.x` to `9.4.0`](#migration-from-93x-to-940)
* [Migration from `9.2.x` to `9.3.0`](#migration-from-92x-to-930)
* [Migration from `8.x.x` to `9.1.x`](#migration-from-60x-to-80x)
* [Migration from `6.0.x` to `8.0.x`](#migration-from-60x-to-80x)
* [Migration from `5.0.x` to `6.0.x`](#migration-from-50x-to-60x)
* [Migration from `3.0.x` to `4.0.x`](#migration-from-30x-to-40x)
* [Migration from `1.x` to `2.x`](#migration-from-1x-to-2x)
* [Migration from `1.3.x` to `1.4.x`](#migration-from-13x-to-14x)
* [Migration from `0.8.x` to `0.9.x`](#migration-from-08x-to-09x)

## Changes in documentation

`Basic In-App notifications` renamed to [Mirror Push notifications](Mirror-push-notifications), `Full featured in-app notifications` renamed to [In-App messages](In-App-messages).

## Migration from `10.x` to `11.0`

Since 11.0.0, the iOS side of the plugin uses **Swift Package Manager (SPM)** only. CocoaPods remains an option only on older plugin versions that still ship a podspec.

### Breaking change: Swift Package Manager only (iOS)

#### Migration steps

1. Make sure you use Flutter 3.44.0 or higher, and enable SPM: `flutter config --enable-swift-package-manager`.
2. Update the plugin to `^11.0.0` and run `flutter pub get`.
3. Remove the CocoaPods artifacts (`pod deintegrate`, `Podfile`, `Podfile.lock`, `Pods`), or, if other dependencies still need CocoaPods, remove only the `MobileMessaging` pods from your `Podfile`.
4. Update your `AppDelegate.swift` as described below.

See the full guide: [Swift Package Manager integration](Swift-Package-Manager-integration).

### Breaking change: `MobileMessagingPluginApplicationDelegate` moved to the iOS SDK

`MobileMessagingPluginApplicationDelegate` is now provided by the iOS SDK's `MobileMessaging` module, instead of the plugin. Its API is unchanged.

| Old (10.x) | New (11.0) |
| --- | --- |
| `import infobip_mobilemessaging` (SPM) or `import MobileMessaging` (CocoaPods) | `import MobileMessaging` |

Call `MobileMessagingPluginApplicationDelegate.install()` after plugin registration in `didInitializeImplicitFlutterEngine`. The [Swift Package Manager guide](Swift-Package-Manager-integration#6-update-the-runners-appdelegate) shows the complete example.

### Breaking change: Objective-C `AppDelegate.m` is no longer supported

Use a Swift `AppDelegate.swift` with plugin 11.0.0 and later. See the [Runner AppDelegate setup](Swift-Package-Manager-integration#6-update-the-runners-appdelegate).

For more details on the iOS SDK changes, see the [iOS SDK migration guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Migration-guides#migration-guide-from-15x-to-16x).

## Migration from `10.4.x` to `10.5.x`

### Breaking change for `ChatViewController`

In 10.5.0, the following `ChatViewController` methods return `Future<void>`.

- `setLanguage(language)`
- `sendContextualData(data, allMultiThreadStrategy)`
- `setWidgetTheme(widgetTheme)`
- `sendChatMessageDraft(draft)`
- `sendChatMessage(message)`
- `sendChatAttachment(attachment)`

Keep the existing method names and arguments. To wait for the native response, make the calling function or callback `async` and `await` the method. Use `try` and `catch` around the awaited call to handle a `PlatformException`.

**Before (10.4.x)**

```dart
void setChatLanguage(ChatViewController controller, String language) {
  controller.setLanguage(language);
}
```

**After (10.5.0)**

```dart
Future<void> setChatLanguage(ChatViewController controller, String language) async {
  try {
    await controller.setLanguage(language);
  } on PlatformException catch (error) {
    log('Could not set the chat language', error: error);
  }
}
```

Import `PlatformException` from `package:flutter/services.dart` and `log` from `dart:developer`. Update any overrides or test doubles that implement these methods with a `void` return type to return `Future<void>`.

### Inbox pagination and deletion

Since 10.5.0, Inbox messages can be fetched page by page with the new `FilterOptions.cursor` and `Inbox.nextCursor`, and deleted with the new `deleteInboxMessages` and `deleteInboxMessagesWithoutToken` APIs. Existing Inbox calls require no migration. Fetches without a `cursor` keep returning the first page of messages. See [Pagination](Inbox#pagination) and [Deleting Inbox messages](Inbox#deleting-inbox-messages) for more info.

## Migration from `9.10.x` to `10.0`

Since 10.0.0, the iOS side of the plugin supports **Swift Package Manager (SPM)** as an alternative to CocoaPods. This is an additive change, as existing CocoaPods-based apps keep working with no changes required. The plugin will still get CocoaPods updates until the CocoaPods Trunk is scheduled to become permanently read-only on December 2nd, 2026.

If you'd like to move your app to SPM, see the full guide: [Swift Package Manager integration](Swift-Package-Manager-integration).

### Breaking change: `compileSdkVersion` bumped to 37 (Android)

The native Android SDK dependency was updated to 16.1.0, which requires `compileSdkVersion 37` (Android 17). Both the plugin's own `android/build.gradle` and generated app projects now compile against API 37.

#### Migration steps

1. Update your app to the plugin's Android 17 requirements: make sure `compileSdkVersion`/`targetSdkVersion` in `android/app/build.gradle` are at least `37`, and that your Android Gradle Plugin/Gradle versions support it.
2. Install the exact `Android SDK Platform 37` (revision `37.0`) package:
   - In Android Studio: **Settings/Preferences > Languages & Frameworks > Android SDK > SDK Platforms**, check **Show Package Details** (bottom right), expand **Android API 37.0**, check **Android SDK Platform 37**, then **Apply**.
   - Or via command line: `sdkmanager "platforms;android-37.0"`.
3. If your app uses Mobile Messaging notification flows, in-app chat, or Infobip RTC calls, validate the upgrade on Android 17 devices and review any permission or lifecycle assumptions in your app code.

## Migration from `9.9.x` to `9.10.x`

Since 9.10.0, Inbox messages can be filtered by multiple topics at once. There are no breaking changes, as this is an additive change and no migration steps are required. See [Inbox](Inbox) for more info.

## Migration from `9.8.x` to `9.9.x`

Since 9.9.0, `Configuration.inAppChatCustomization` deprecated field was removed from configuration options. Use `InfobipMobilemessaging.setChatCustomization(ChatCustomization)` and 
`InfobipMobilemessaging.setWidgetTheme('themeName')` instead to customise InAppChat.

## Migration from `9.6.x` to `9.7.x`

- The extension no longer imports the full `MobileMessaging` SDK. Instead, it uses the standalone `MobileMessagingNotificationExtension` module.
- The `mmine` Ruby Gem (version 2.0.0+) now generates extension code that imports `MobileMessagingNotificationExtension` instead of `MobileMessaging`.
- The `--application-code` and `--static-linkage` flags have been removed from `mmine` — they are no longer needed.

### Migration steps

#### 1. Update the Infobip Mobile Messaging Flutter Plugin version to the latest one

Update pubspec.yaml — change the version constraint for the package, e.g.:  
```yaml
      dependencies:                          
        infobip_mobilemessaging: ^9.7.x  
```                         

#### 2. Update/install mmine gem

```bash
$ sudo gem install mmine
```

Verify you have version **2.0.0** or later:
```bash
$ gem list mmine
```              
            
#### 3. Remove the old Notification Service Extension

In Xcode:
1. Select the `MobileMessagingNotificationServiceExtension` target in your project navigator.
2. Delete the target (select the target, press **Delete** or right-click > Delete).
3. Remove all files associated with the extension group: `NotificationService.swift`, `Info.plist`, and the `.entitlements` file.
4. Remove the extension target entry from your Podfile (the block containing `MobileMessagingNotificationExtension` or `inherit! :search_paths`), then run `pod deintegrate` followed by `pod install` to clean up stale build settings.                           

#### 4. Re-integrate the extension

Follow the [Delivery improvements and rich content notifications](Delivery-improvements-and-rich-content-notifications) guide to set up the new extension using `mmine integrate`.

### Custom NotificationService.swift

If you have customised your `NotificationService.swift` (e.g. modifying notification content, handling badge counts, or supporting multiple push providers), you will need to update your code after re-integration:

| Old (9.6.x) | New (9.7.x) |
| --- | --- |
| `import MobileMessaging` | `import MobileMessagingNotificationExtension` |
| `MM_MTMessage.isCorrectPayload(userInfo)` | `MobileMessagingNotificationServiceExtension.isCorrectPayload(userInfo as? [String: Any] ?? [:])` |

The `MobileMessagingNotificationServiceExtension.didReceive` and `serviceExtensionTimeWillExpire` APIs remain the same.

## Migration from `9.3.x` to `9.4.0`

See the detailed migration guide: [Migration from 9.3.x to 9.4.0](Migration-from-9.3.x-to-9.4.0)

## Migration from `9.2.x` to `9.3.0`

Since version 9.3.0, the `logging` parameter has been moved from iOS-specific settings to the top-level configuration, making it available for both iOS and Android platforms.

### Logging configuration change

**Before:**
```dart
Configuration(
    applicationCode: '<Your Application Code>',
    iosSettings: IOSSettings(
        logging: true,
        // iOS specific configuration
    ),
    androidSettings: AndroidSettings(
        // Android specific configuration
    ),
)
```

**After:**
```dart
Configuration(
    applicationCode: '<Your Application Code>',
    logging: true,
    iosSettings: IOSSettings(
        // iOS specific configuration
    ),
    androidSettings: AndroidSettings(
        // Android specific configuration
    ),
)
```

The logging feature now works on both iOS and Android, forwarding platform native logs to Flutter's console. For more information, see [How to enable logging](How-to-enable-logging).

## Migration from `8.x.x` to `9.1.x`

Since 9.1.0, the iOS deployment target has been increased from iOS 13 to iOS 15.

## Migration from `6.0.x` to `8.0.x`

Since 8.0.0, the iOS deployment target has been increased from iOS 12 to iOS 13.

### Changes in InAppChat

iOS only parameter `shouldHandleKeyboardAppearance` has been moved out of InAppChatExtras in the SDK initialisation, to the class ChatCustomization.

## Migration from `5.0.x` to `6.0.x`

Since this version, Gradle's declarative approach is used, [official migration guide](https://docs.flutter.dev/release/breaking-changes/flutter-gradle-plugin-apply). While your projects can keep the [legacy imperative apply script](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Applying-Firebase-configuration-in-MobileMessaging-Flutter-plugin-old) method, for the Plugin DSL approach see [this page](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Applying-Firebase-configuration-in-MobileMessaging-Flutter-plugin).

For [WebRTC](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/webrtc-calls-and-ui) enablement, flag should be present in `gradle.properties` file:
```groovy
withWebRTCUI=true
```

## Migration from `3.0.x` to `4.0.x`

From this version we've added support for [Full-featured In-App notifications](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/In-app-notifications#full-featured-in-app-notifications).

## Migration from `1.x` to `2.x`

### Changes for the WebRTCUI

Because the major release of Infobip WebRTC SDK 2.0, content and setup exclusive of [Infobip WebRTC SDK 1.x will be deprecated](https://www.infobip.com/docs/voice-and-video/webrtc#set-up-web-and-in-app-calls) on 31/10/2023. The previous WebRTC application you used must be replaced with two new separate models: [WebRTC Application](https://www.infobip.com/docs/cpaas-x/application-and-entity-management) and WebRTC Push Configuration.

To enable calls you need to set up [WebRTC Push `configurationId`](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/webrtc-calls-and-ui#configuration-setup) and pass it to the
`configuration` object instead of deprecated `applicationId`.

Replace old configuration:

```dart
Configuration(
    ...
    webRTCUI: WebRTCUI(
      applicationId: 'your webrtc application id'
    )
    ...
));
```

with new:

```dart
Configuration(
    ...
    webRTCUI: WebRTCUI(
      configurationId: 'Your WebRTC Push configuration id'
    )
    ...
));
```

## Migration from `1.3.x` to `1.4.x`

If you used customization previously, you will need to replace:
```dart
mobileMessaging.setupiOSChatSettings({
        title: 'Chat title',
        sendButtonColor: '#FF0000',
        navigationBarItemsColor: '#FF0000',
        navigationBarColor: '#FFFF00',
        navigationBarTitleColor: '#FF0000',
})
```
with:
```dart
MobileMessaging.setupChatSettings(
	toolbarTitle: 'Chat title',
    sendButtonTintColor: '#FF0000',
    toolbarTintColor: '#FF0000',
    toolbarBackgroundColor: '#FFFF00',
    toolbarTitleColor: '#FF0000',
)
```
this settings will be applied for both platform instead of iOS only.

__Notice__:  If you used Android settings in the styles.xml, they will be overridden by `Mobile Messaging.setup ChatSettings` method.

## Migration from `0.8.x` to `0.9.x`
Added option to register to `POST_NOTIFICATIONS` [permission for Android 13](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Android-13-Notification-Permission-Handling).
