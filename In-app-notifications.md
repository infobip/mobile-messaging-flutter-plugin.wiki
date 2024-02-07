* [Intro](#intro)
* [Full-featured In-app notifications](#full-featured-in-app-notifications)
    * [Enabling Full-featured In-apps](#enabling-full-featured-in-apps)
    * [Android](#android)
    * [iOS](#ios)
* [Basic In-app notifications](#basic-in-app-notifications)
    * [Usage](#usage)
        * [Send message](#send-message)
    * [Modal](#modal)
    * [Banner](#banner)
* [Handling actions](#handling-actions)


## Intro

In-app messages allow for communicating with mobile users. A message can include banners, pop-ups, and other formats that appear on a screen of mobile applications while users are interacting with it.

## Full-featured In-app notifications

Feature is available from [4.0.0](https://github.com/infobip/mobile-messaging-flutter-plugin/releases/tag/4.0.0) version.

### Enabling Full-featured In-apps

Full-featured In-app notifications are disabled by default. When disabled, the `MMNotificationMessageReceived` event will still be triggered, but the In-app won't be processed nor displayed within WebView.
> ### Notice
> Enabling this feature also enables JavaScript execution on the webView for the feature proper work.

To set up Full-featured In-app for the [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin) plugin, add `fullFeaturedInAppsEnabled: true` into your configuration:
```dart
await InfobipMobilemessaging.init(mmconfiguration.Configuration(
  ...
  fullFeaturedInAppsEnabled: false,
  ...
``` 

### Android

For more information about Full-featured In-app notifications on Android platform, please refer to [Android SDK Full-Featured In-apps documentation](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In-app-notifications#full-featured-in-app-notifications)

### iOS

For more information about Full-featured In-app notifications on iOS platform, please refer to [iOS SDK Full-Featured In-apps documentation](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-notifications#full-featured-in-app-notifications)

## Basic In-app notifications

### Usage
#### Send message
After you integrated Mobile Messaging SDK into your app, you just need to send a message using [Push HTTP](https://www.infobip.com/docs/mobile-app-messaging/send-mobile-app-messages-over-api) or [OMNI](https://www.infobip.com/docs/mobile-app-messaging/send-push-over-omni-api) API providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

Tapping the action should trigger `actionTapped` event where you can act upon the received action identifier.

### Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the In-app notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal In-app notification is supported for silent push notifications as well as for cases when the end user opted out from push notifications at OS level, so that mobile users can be targeted with In-app message waiting them in the application and not get disturbed with notification on lock screen.

Modal In-app notification displays only the most recently received message with In-app enabled. In case of non-interactive messages, modal In-app alert will have default actions: "Cancel" and "Open".

| Android | iOS |
| --- | --- |
|<img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppDefaultActionsAndroid.png?raw=true" alt="In app dialog with default actions in Android" height="220px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/InAppDefaultActionsIos.png?raw=true" alt="In app dialog with default actions in iOS" height="220px"/> |

If the sent notification didn’t have any category, In-app alert will be shown with default actions (localized texts):

| Action | Android action ID | iOS action ID | Foreground |
| --- | --- | --- | --- |
| `Cancel` | `mm_cancel` | `com.apple.UNNotificationDismissActionIdentifier` | false |
| `Open` | `mm_open` | `com.apple.UNNotificationDefaultActionIdentifier` | true |

For [interactive notifications](Interactive-notifications), actions defined for category will be displayed.

| Android | iOS |
| --- | --- |
|<img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppPredefinedActionsAndroid.png?raw=true" alt="In app dialog with predefined actions (interactive) in Android" height="220px"/> | <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/InAppPredefinedActionsIos.png?raw=true" alt="In app dialog with predefined actions (interactive) in iOS" height="220px"/> |


### Banner
Temporary banners will simply appear at the top of your screen and then disappear after few seconds. When `inAppStyle` notification option is set to `BANNER` for API call or in Portal campaign settings, the In-app notification will be shown up in the following cases:
- notification is received when application is in foreground state.

| Android | iOS |
| --- | --- |
|<img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/InAppBanner.png?raw=true" alt="In app banner in Android" height="100px"/>|<img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/banner.png?raw=true" alt="In app banner in iOS" height="200px"/>|

**iOS specific**: It is worth to mention that unlike modal notifications, banner notifications will be also added to Notification Center if not any actions were performed by user.

<img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/banner_notification_center.png?raw=true" alt="In app banner in iOS notification center" width="250px"/>

## Handling actions

The following on-tap actions are supported for the Banner and for the action buttons of other In-app notification types:

- Open URL in browser
- Open URL within the webView
- [Open page in mobile app](How-to-use-"deeplink"-to-land-user-to-a-particular-app-page?)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F)

Additionally, MobileMessaging plugin will trigger:

- `notificationTapped` [event](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Library-events) if user tapped the banner In-app notification
- `actionTapped` [event](https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/Library-events) if user tapped action button of the Pop-up or Fullscreen notification

Example of handling `actionTapped` event:
```javascript
import { mobileMessaging } from 'infobip-mobile-messaging-react-native-plugin';

mobileMessaging.subscribe(
    'actionTapped',
    eventData => {
        console.log('Event received', eventData);
    }
);
```