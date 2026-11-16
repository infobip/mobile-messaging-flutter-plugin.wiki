* [Mirror push notifications](#Mirror-push-notifications)
    * [Usage](#usage)
        * [Send message](#send-message)
    * [Modal](#modal)
    * [Banner](#banner)
* [Handling actions](#handling-actions)

## Mirror push notifications

> #### Notice
> Previously known as `Basic In-App notifications`, check [public documentation](https://www.infobip.com/docs/mobile-app-messaging/push-notification#mirror-push-notifications).

In addition to showing a push notification, you can show the notification within the app. When the end user is using the app, the notification is displayed as a pop-up within the app and overlaps a part of the screen. Use this feature for scenarios when you want to get the full attention of the end user and ask them to do something.

- If the end user misses a push notification, they can get the notification within their app.
- Mirrored push notifications are triggered within the app even if the end user has opted out from push notifications.

### Usage
#### Send message
After you integrated Mobile Messaging SDK into your app, you just need to send a message using Push HTTP [single](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) or [OMNI](https://www.infobip.com/docs/api/channels/omni-failover/send-omni-failover-message) API providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

Tapping the action should trigger `actionTapped` event where you can act upon the received action identifier.

### Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the Mirror push notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal Mirror push notification is supported for silent push notifications as well as for cases when the end user opted out from push notifications at OS level, so that mobile users can be targeted with Mirror push notification waiting them in the application and not get disturbed with notification on lock screen.

Modal Mirror push notification displays only the most recently received message with Mirror push enabled. In case of non-interactive messages, modal Mirror push alert will have default actions: "Cancel" and "Open".

| Android                                                                                                                                                                                          | iOS                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppDefaultActionsAndroid.png?raw=true" alt="Mirror push dialog with default actions in Android" height="220px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/InAppDefaultActionsIos.png?raw=true" alt="Mirror push dialog with default actions in iOS" height="220px"/> |

If the sent notification didn’t have any category, Mirror push alert will be shown with default actions (localized texts):

| Action | Android action ID | iOS action ID | Foreground |
| --- | --- | --- | --- |
| `Cancel` | `mm_cancel` | `com.apple.UNNotificationDismissActionIdentifier` | false |
| `Open` | `mm_open` | `com.apple.UNNotificationDefaultActionIdentifier` | true |

For [interactive notifications](Interactive-notifications), actions defined for category will be displayed.

| Android                                                                                                                                                                                                              | iOS                                                                                                                                                                                                      |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppPredefinedActionsAndroid.png?raw=true" alt="Mirror push dialog with predefined actions (interactive) in Android" height="220px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/InAppPredefinedActionsIos.png?raw=true" alt="Mirror push dialog with predefined actions (interactive) in iOS" height="220px"/> |

#### Customize button text color

##### Android
Button text color on Mirror push dialog can be defined in a style named `InAppDialog`, such as:
```xml
<style name="InAppDialog" parent="Theme.AppCompat.Light.Dialog.Alert">
    <item name="buttonBarNegativeButtonStyle">@style/DialogButtonStyle</item>
    <item name="buttonBarPositiveButtonStyle">@style/DialogButtonStyle</item>
</style>

<style name="DialogButtonStyle" parent="Widget.AppCompat.Button.ButtonBar.AlertDialog">
    <item name="android:textColor">@android:color/black</item>
</style>
```

### Banner
Temporary banners will simply appear at the top of your screen and then disappear after few seconds. When `inAppStyle` notification option is set to `BANNER` for API call or in Portal campaign settings, the Mirror push notification will be shown up in the following cases:
- notification is received when application is in foreground state.

| Android                                                                                                                                                      | iOS                                                                                                                                             |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppBanner.png?raw=true" alt="Mirror push banner in Android" height="100px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/banner.png?raw=true" alt="Mirror push banner in iOS" height="200px"/> |

**iOS specific**: It is worth to mention that unlike modal notifications, banner notifications will be also added to Notification Center if not any actions were performed by user.

<img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/banner_notification_center.png?raw=true" alt="Mirror push banner in iOS notification center" width="250px"/>

## Handling actions

The following on-tap actions are supported for the Banner and for the action buttons of other Mirror push notification types:

- Open URL in browser
- Open URL within the webView
- [Open page in mobile app](How-to-use-'deeplink'-to-land-user-to-a-particular-app-page)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink))

> **Security Note**: For enhanced security when opening URLs, you can configure trusted domains to restrict which URLs the SDK is allowed to open. See [Trusted Domains Security](Trusted-Domains-Security) for more information.

Additionally, MobileMessaging plugin will trigger:

- `notificationTapped` [event](Library-events) if user tapped the banner Mirror push notification
- `actionTapped` [event](Library-events) if user tapped action button of the Pop-up or Fullscreen notification

Example of handling `actionTapped` event:
```dart

InfobipMobilemessaging.on(
    'actionTapped',
    (String eventData) => {
        log('Event received: $eventData');
    }
);
```
