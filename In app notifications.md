In-app notifications are alerts shown in foreground when user opens the app.
## Usage
### Send message
After you integrated Mobile Messaging SDK into your app, you just need to send a message using [Push HTTP](https://www.infobip.com/docs/mobile-app-messaging/send-mobile-app-messages-over-api) or [OMNI](https://www.infobip.com/docs/mobile-app-messaging/send-push-over-omni-api) API providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

Tapping the action should trigger `actionTapped` event where you can act upon the received action identifier.

## Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal In-app notification is supported for silent push notifications as well as for cases when the end user opted out from push notifications at OS level, so that mobile users can be targeted with in-app message waiting them in the application and not get disturbed with notification on lock screen.

Modal In-app notification displays only the most recently received message with in-app enabled. In case of non-interactive messages, modal in-app alert will have default actions: "Cancel" and "Open".

| Android | iOS |
| --- | --- |
|<img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppDefaultActionsAndroid.png?raw=true" alt="In app dialog with default actions in Android" height="220px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/InAppDefaultActionsIos.png?raw=true" alt="In app dialog with default actions in iOS" height="220px"/> |

If the sent notification didn’t have any category, in-app alert will be shown with default actions (localized texts):

| Action | Android action ID | iOS action ID | Foreground |
| --- | --- | --- | --- |
| `Cancel` | `mm_cancel` | `com.apple.UNNotificationDismissActionIdentifier` | false |
| `Open` | `mm_open` | `com.apple.UNNotificationDefaultActionIdentifier` | true |

For [interactive notifications](Interactive-notifications), actions defined for category will be displayed.

| Android | iOS |
| --- | --- |
|<img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppPredefinedActionsAndroid.png?raw=true" alt="In app dialog with predefined actions (interactive) in Android" height="220px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/InAppPredefinedActionsIos.png?raw=true" alt="In app dialog with predefined actions (interactive) in iOS" height="220px"/> |

## Banner
Temporary banners will simply appear at the top of your screen and then disappear after few seconds. When `inAppStyle` notification option is set to `BANNER` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received when application is in foreground state.

| Android | iOS |
| --- | --- |
|<img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppBanner.png?raw=true" alt="In app banner in Android" height="100px"/>|<img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/banner.png?raw=true" alt="In app banner in iOS" height="200px"/>|

**iOS specific**: It is worth to mention that unlike modal notifications, banner notifications will be also added to Notification Center if not any actions were performed by user.

<img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/banner_notification_center.png?raw=true" alt="In app banner in iOS notification center" width="250px"/>