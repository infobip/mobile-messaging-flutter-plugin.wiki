**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customize In-app chat view](#customize-in-app-chat-view)
- [Handle notification taps](#handle-notification-taps)
- [In-app chat view usage as React component](#in-app-chat-view-usage-as-react-component)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Unread chat push messages counter](#unread-chat-push-messages-counter)

# Intro
To setup In-app chat for Mobile Messaging plugin, put `inAppChatEnabled: true` in configuration:
```dart
InfobipMobilemessaging.init(Configuration(
        ...
        inAppChatEnabled: true,
        ...
));
```
Fully setup in-app chat you can find in Example app [How-to-start-Example-app](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/How-to-start-Example-app)

# Display In-app chat view
By default in-app chat screen will be displayed with toolbar and back button at the left corner for closing the screen.
```dart
InfobipMobilemessaging.showChat()
```
<table class="image">
<tr>
<td width=50%><img src="https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/images/InAppChat-Android.png?raw=true?raw=true" alt="android_chat_screen"/></td>
<td width=50%><img src="https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/images/InAppChat-iOS.PNG?raw=true?raw=true" alt="ios_chat_screen"/></td>
</tr>
<caption align="bottom"><b>Examples of Android and iOS in-app-chat</b></caption>
</table>
You can configure presenting options for iOS, so that in-app chat screen will be displayed with toolbar and x button for iOS.

```dart
InfobipMobilemessaging.showChat(shouldBePresentedModallyIOS: true);
```

# Customize In-app chat view

You can define your own custom appearance for chat view. If it's not defined, these settings will be setup from web widget configuration from Infobip Portal.

## iOS

* `title` (String) - title for the top bar
* `sendButtonColor` (String) - in hex format, tint color for Send button
* `navigationBarItemsColor` (String) - in hex format, tint color of top bar
* `navigationBarColor` (String) - in hex format, color of top bar
* `navigationBarTitleColor` (String) - in hex format, color of title of top bar

```dart
InfobipMobilemessaging.setupiOSChatSettings(IOSChatSettings(
    title: 'Chat Title',
    sendButtonColor: '#FF0000',
    navigationBarItemsColor: '#FF0000',
    navigationBarColor: '#FFFF00',
    navigationBarTitleColor: '#FF0000',
));
```
## Android
You will need to add `IB_AppTheme.Chat` in `styles.xml`, announcing colors in `colors.xml`.
```xml
    <style name="IB_AppTheme.Chat">
        <item name="colorPrimary">@color/primaryColor</item> <!-- color of toolbar background and send chat button tint -->
        <item name="colorPrimaryDark">@color/primaryLightColor</item> <!-- color of status / notification bar -->
        <item name="colorControlNormal">@color/primaryDarkColor</item> <!-- color of navigation icon in toolbar -->
        <item name="titleTextColor">@color/primaryTextColor</item> <!-- color of toolbar title text -->
    </style>
```

To customize title add `ib_chat_view_title` to `strings.xml`
```xml
<resources>
    ...
    <string name="ib_chat_view_title">My Chat Title</string>
</resources>
```

# Handle notification taps
Mobile Messaging Plugin has `notificationTapped` event, which will be sent when user opens the app by tapping on the notification alert. Note that chat messages may be recognised by `chat` attribute:

```dart
InfobipMobilemessaging.on(
    LibraryEvent.NOTIFICATION_TAPPED,
    (Message message) => {
          if (message.chat) {print('Chat message tapped')}
        });
```

# Sending attachments
We've added sending attachments support, more info in [iOS SDK docs](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments), [Android SDK docs](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#sending-attachments)

# Attachments preview

For saving attachments to photo library you will need to add additional permissions

* [More info about iOS permissions](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)
* [More info about Android permissions](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#attachments-preview)

# Supported attachment types
* [Supported attachment types for iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#supported-attachment-types)
* [Supported attachment types for Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#supported-attachment-types)

# Unread chat push messages counter

An API is available to get and reset current unread chat push messages counter. The counter increments each time the application receives chat push message (this usually happens when chat screen is inactive or the application is in background/terminated state).
In order to get current counter value use following API:
```dart
int counter = await InfobipMobilemessaging.getMessageCounter();
```

MobileMessaging SDK automatically resets the counter to 0 whenever user opens the chat screen. However, use the following API in case you need to manually reset the counter:
```dart
InfobipMobilemessaging.resetMessageCounter();
```

You can register to event `inAppChat.unreadMessageCounterUpdated`, in order to get updates of the counter in runtime.