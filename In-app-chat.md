**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Intro](#intro)
- [Example application](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/How-to-start-Example-app)
- [Display In-app chat screen](#display-in-app-chat-screen)
  - [Check chat availability before displaying](#check-chat-availability-before-displaying)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customer's Chat History](#customers-chat-history)
- [Push notifications](#push-notifications)
  - [Handle notification taps](#handle-notification-taps)
  - [Customize notifications](#customize-notifications)
  - [Unread notifications counter](#unread-notifications-counter)
- [In-app chat events](#in-app-chat-events)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Multiple chat threads](#multiple-chat-threads)
- [Authenticated chat](#authenticated-chat)
- [Handle chat errors](#handle-chat-errors)
- [Voice and video calls](#voice-and-video-calls)
- [Example application](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/How-to-start-Example-app)
- [In-app chat UI](#in-app-chat-ui)
  - [New design](#new-design)
  - [Legacy design](#legacy-design)
- [Troubleshooting](#troubleshooting)

# Intro

In-app chat is the mobile component for connecting and interacting with [Infobip's LiveChat](https://www.infobip.com/docs/live-chat) product. In-app chat is built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin#mobile-messaging-sdk-plugin-for-flutter) and that's why Mobile Messaging should be included into your application and properly configured. In-app chat requires from you a careful setup, both in your mobile app and in your [Infobip account](https://portal.infobip.com/login). The following steps must be prepared in order to ensure the chat communication:

1. Include and setup [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin#mobile-messaging-sdk-plugin-for-flutter) plugin in your application. If you haven't already, please follow its [Quick start guide](https://github.com/infobip/mobile-messaging-flutter-plugin#quick-start-guide) carefully. Only by being able to receive a [`pushRegistrationId`](How-do-I-get-Infobip's-unique-(push-registration)-ID) in your device, you'll be able to successfully connect to In-app chat in the next steps.


2. Create a [LiveChat Widget](https://www.infobip.com/docs/live-chat/getting-started#web-widget) and [connect](https://www.infobip.com/docs/live-chat/getting-started#installation-mobile-in-app-chat) it with the [Mobile Messaging application profile](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-and-enable-a-mobile-application-profile) you created in step 1 to the widget configuration.


3. Setup In-app chat for [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-flutter-plugin#mobile-messaging-sdk-plugin-for-flutter) plugin, put `inAppChatEnabled: true` in configuration:
```dart
InfobipMobilemessaging.init(Configuration(
        ...
        inAppChatEnabled: true,
        ...
));
```

# Display In-app chat screen

In-app chat provides a built-in chat screen which you can quickly embed into your own application. It contains a **navigation toolbar**, a **messages list** and the **message text and attachment input**. For a more flexible approach to show chat, such as hiding the toolbar and/or the input to replace them with your own, check the next section [Display In-app chat view](#display-in-app-chat-view).  If instead you prefer to use our provided components, initialize In-app chat screen with just one line of code:

```dart
InfobipMobilemessaging.showChat()
```

<table class="image">
<tr>
<td width=50%><img src="images/InAppChatNewDesign.png" alt="android_chat_screen"/></td>
<td width=50%><img src="images/InAppChat-iOS.PNG" alt="ios_chat_screen"/></td>
</tr>
<caption align="bottom"><b>Examples of Android and iOS In-app chat</b></caption>
</table>

It will immediately open the chat screen on top of the current screen. It is a quick and simple to integrate full screen end-to-end chat solution.

## Check chat availability before displaying

Before displaying the chat, you may want to verify that the chat is ready to be shown (otherwise blank page is shown). In-app chat is considered ready when the widget configuration has been synced and Infobip's unique push registration ID has been issued. Use the `isChatAvailable()` method to check availability:

```dart
bool isAvailable = await InfobipMobilemessaging.isChatAvailable();
if (isAvailable) {
  InfobipMobilemessaging.showChat();
} else {
  // Handle unavailable chat - show message to user or retry later
  print('Chat is not available yet');
}
```

You can also monitor chat availability changes in real-time by subscribing to the `inAppChat.chatAvailabilityUpdated` event. See [In-app chat events](#in-app-chat-events) for more details.

# Display In-app chat view

In-app chat provides `ChatView` widget where you have much more control over the chat. The widget offers many public functions and properties, such as control over the visibility of navigation toolbar and message input, and the possibility of replacing with your own. Although you have a full control over the chat screen content, there are some steps we recommend you to follow:

Full code of example integration of `ChatView` can be checked in the [Example application](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/lib/screens/chat/screen_chat_view.dart).

1. Create base skeleton of stateful widget and build `ChatView`. `ChatView` constructor optional arguments `withToolbar` and `withInput` allows you to define visibility of navigation toolbar and message input. The only mandatory argument `onNativeViewCreated` callback function provides you with a `ChatViewController`, which offers the public functions to control the chat.
```dart
import 'package:flutter/widgets.dart';
import 'package:infobip_mobilemessaging/models/chat/chat_view.dart';

class ChatViewDemo extends StatefulWidget {
  const ChatViewDemo({super.key});

  @override
  State createState() => _ChatViewDemoState();
}

class _ChatViewDemoState extends State<ChatViewDemo> {
  ChatViewController? _chatViewController;

  @override
  void initState() {
    super.initState();
  }

  @override
  void dispose() {
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ChatView(
      withInput: true,
      withToolbar: true,
      onNativeViewCreated: _onNativeViewCreated,
    );
  }

  void _onNativeViewCreated(ChatViewController controller) {
    _chatViewController = controller;
  }
}
```

2. Use the `ChatViewController` to subscribe chat events and much more, see [controller public functions](#chatviewcontroller-public-functions) for more details. You can find all chat events in the `ChatViewEvent` class.
```dart

import 'dart:developer';

import 'package:infobip_mobilemessaging/models/chat/chat_view.dart';
import 'package:infobip_mobilemessaging/models/chat/chat_view_event.dart';

...

  void _subscribeToEvents() {
    _chatViewController?.on(
        ChatViewEvent.chatViewChanged, (String chatView) => {
          log('chat view changed: $chatView'),
        }
    );
  }

...

```

3. Important note on iOS: when using the ChatView [mentioned here](#display-in-app-chat-view), instead of the chat screen from showChat() method, you need to define, in the chat customisation, the variable `shouldHandleKeyboardAppearance` as false, so it is Flutter the one defining the frames when keyboard appear, and not the native chat. Otherwise, the chat input would be moved up twice.

## `ChatViewController` public functions

Await chat actions such as `setLanguage()` to wait for the native response and catch platform errors. See the [10.5.0 migration guide](Migration-Guides#breaking-change-for-chatviewcontroller) for an example.

```dart
  /**
   * Navigates chat from [THREAD] back to [THREAD_LIST] destination in multithread chat.
   * It does nothing if widget is not multithread.
   * All multi-thread chat destinations:
   * LOADING, THREAD_LIST, LOADING_THREAD, THREAD, CLOSED_THREAD, SINGLE_MODE_THREAD
   */
  void showThreadsList();

  /**
   * Set the language of the chat.
   * Parameter [language] in locale format e.g.: en-US
   */
  Future<void> setLanguage(String language);

  /**
   * Set contextual data of the chat.
   * If the function is called when the chat is loaded data will be sent immediately, otherwise they will be sent to the chat once it is loaded.
   * Every function invocation will overwrite the previous contextual data.
   * See [ChatViewEvent.chatLoaded] to detect if chat is loaded.
   * Parameter [data] in JSON string format
   * Parameter [allMultiThreadStrategy] multithread strategy flag, true -> ALL, false -> ACTIVE
   */
  Future<void> sendContextualData(String data, bool allMultiThreadStrategy);

  /**
   * Deprecated function, use the new chat design together with [setUIMode] instead.
   * 
   * Set the theme of the Livechat Widget for the legacy chat design.
   * You can define widget themes in [https://portal.infobip.com/apps/livechat/widgets"](Live chat widget setup page) in Infobip Portal, section `Advanced customization`.
   * Please check widget [https://www.infobip.com/docs/live-chat/widget-customization](documentation) for more details.
   * Function allows to change widget theme while chat is shown - in runtime.
   * If you set widget theme before chat is initialized by [InAppChatView.init] the theme will be used once chat is loaded.
   * Parameter [widgetTheme] unique theme name, empty or blank value is ignored.
   * Await the returned [Future] for the native response and to catch errors.
  @Deprecated('Legacy chat design only. Use the new chat design together with setUIMode().')
   */
  Future<void> setWidgetTheme(String widgetTheme);
  
  /**
   * Sets the UI mode of the chat.
   * This method has no effect on iOS.
   */
  Future<void> setUIMode(ChatUIMode mode);

  /**
   * Sends draft message to be show in chat to peer's chat.
   * Parameter [draft] message to be sent
   */
  Future<void> sendChatMessageDraft(String draft);

  /**
   * Sends message to the chat.
   * Parameter [message] message to be send, max length allowed is 4096 characters
   */
  Future<void> sendChatMessage(String message);

  /**
   * Sends attachment to the chat.
   * Parameter [attachment] attachment to be send
   */
  Future<void> sendChatAttachment(ChatViewAttachmentData attachment);

  /**
   * Returns true if chat is synchronized and multithread feature is enabled, otherwise returns false.
   */
  Future<bool> isMultithread();

  /**
   * Registers a callback for the given event name.
   * [ChatViewEvent] class provides constants of all available events names
   */
  Future<void> on(String eventName, Function callback);

  /**
   * Unregisters a callback for the given event name.
   */
  Future<void> unregister(String eventName, Function? callback);

  /**
   * Unregisters all callbacks for the given event name.
   */
  Future<void> unregisterAllHandlers(String eventName);

  /**
   * Sets the chat exception handler in case you want to intercept and
   * display the errors coming from the chat on your own (instead of relying on the prebuild error banners).
   *
   * The `exceptionHandler` is a function that receives the exception. Passing `null` will remove the previously set handler.
   *
   * `dart
   * await _chatViewController?.setExceptionHandler((ChatException exception) async (
   *   print('Received exception: $exception');
   *  (}, (error) {
   *   print('Flutter app: Received exception ended with error $error');
   * }
   * `
   * Parameter [exceptionHandler] is a function that receives an ChatException when it happens. Passing `null` will remove the previously set handler.
   * Parameter [onError] is an optional error handler for catching exceptions thrown when listening for exceptions.
   */
  Future<void> setExceptionHandler(
    Future<void> Function(ChatException exception)? exceptionHandler, [
    void Function(Object error)? onError,
  ])
```

# Customer's Chat History

Once your app is installed, it is assigned a set of IDs for receiving push notifications and connecting to LiveChat. Additionally, a mostly empty "person" entity is automatically created on the Infobip side as part of the installation. For more details, see another page explaining [users and installations terminology](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Users-and-installations).

While having an anonymous customer/person fits some use cases, most likely you'll have an authenticated customer you can/want to identify (for example, by their email, phone number, or some other unique ID). To do so, use the [Personalize feature](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) of the Mobile messaging SDK. You can link your customer to your app installation and also you'll be able to recover a chat history with that customer.

Once your app has received the push registration, [personalize your customer](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers). Next time the chat shows up, previously sent messages will be present, recovering the open conversation.

There is also an option to [depersonalize](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Users-and-installations#depersonalization) a customer. This reverts the customer to its original, anonymous state emptying the chat history. This is a common/suggested practice for log-out flows.

# Push notifications

In-app chat decides automatically when to send push notifications for incoming messages events based on the following rules:
* If In-app chat is not loaded/disconnected => push notifications will be sent.
* If your app is in the background or a device is locked regardless of its connection status => push notifications will be sent.
* If the app is in the foreground and In-app chat is loaded/connected => push notification will NOT be sent.

In Android In-app chat connection is established and stopped based on component [lifecycle](https://developer.android.com/topic/libraries/architecture/lifecycle#lc). Chat connection is active only when [`Lifecycle.State`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State) is at least [`Lifecycle.State.STARTED`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State#STARTED). Chat connection is stopped when [`Lifecycle.State`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State) is below [`Lifecycle.State.STARTED`](https://developer.android.com/reference/androidx/lifecycle/Lifecycle.State#STARTED).

In iOS chat could be loaded/connected but your app may have it hidden (e.g. behind another view) we provide you with the flexibility to control its connection. You can still receive push notifications in the foreground with these methods: `stopConnection` and `restartConnection`. Usage example:

```dart
InfobipMobilemessaging.showChat();
// Hide the chat, e.g., by displaying a new modal on top of it
InfobipMobilemessaging.stopConnection();
// Push notifications for new message events will start coming to the device
// When you detect that a chat is visible again to a user, you can reload the chat and stop push notifications by invoking:
InfobipMobilemessaging.restartConnection();
```

## Handle notification taps

`Configuration.inAppChatPushNavigationEnabled` controls whether tapping a chat push notification navigates to In-app chat automatically. It is `false` by default. With the flag omitted or set to `false`, the tap opens the app without automatically showing the In-app chat screen, so your app can decide where to navigate.

Set the flag to `true` in `Configuration` to enable automatic navigation:

```dart
await InfobipMobilemessaging.init(Configuration(
  applicationCode: '<Your app code>',
  inAppChatEnabled: true,
  inAppChatPushNavigationEnabled: true,
));
```

When enabled, a chat push notification tap opens the In-app chat screen. If the notification identifies a thread and the chat is configured for multiple threads, the screen opens in that thread.

### Notification tap event

The plugin emits `LibraryEvent.notificationTapped` when the user taps a notification, whether automatic chat navigation is enabled or disabled. The callback receives a `Message`; check its `chat` field to recognize a chat notification.

When automatic navigation is disabled, you can use this event to decide whether to show In-app chat or another screen. When automatic navigation is enabled, avoid opening another chat screen from the callback for the same notification.

```dart
InfobipMobilemessaging.on(LibraryEvent.notificationTapped, (Message message) {
  if (message.chat == true) {
    // Handle the chat notification tap if your app manages navigation.
  }
});
```

## Customize notifications

Set title and message body in in-app chat notifications and override default values.
Default value for title is `Chat message`.
Default value for body is original message content from push notification.
To use default values again you have to set `setChatPushTitle(null)` and `setChatPushBody(null)`.
Supported only by Android platform.
```dart
InfobipMobilemessaging.setChatPushTitle("Custom notification title");
InfobipMobilemessaging.setChatPushBody("Custom notification body");
```

## Unread notifications counter

An API is available to get and reset current unread chat push messages counter. The counter increments each time the application receives chat push message (this usually happens when chat screen is inactive or the application is in background/terminated state).
In order to get current counter value use following API:
```dart
int counter = await InfobipMobilemessaging.getMessageCounter();
```

MobileMessaging SDK automatically resets the counter to 0 whenever user opens the chat screen. However, use the following API in case you need to manually reset the counter:
```dart
InfobipMobilemessaging.resetMessageCounter();
```
You can register to the event `unreadMessageCounterUpdated` with `inAppChat.unreadMessageCounterUpdated` value, in order to get updates of the counter in runtime.

# In-app chat events

In-app chat library supports all [core SDK library events](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Library-events) plus following chat specific events:
All In-app chat events are currently supported only in Android.

| Event                                     | Parameters                                                                                                                    | Description                                                              |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| `inAppChat.unreadMessageCounterUpdated`   | Unread messages count                                                                                                         | Triggered when number of unread messages is changed.                     |
| `inAppChat.viewStateChanged`              | In-app chat view name: `LOADING`, `THREAD_LIST`, `LOADING_THREAD`, `THREAD`, `CLOSED_THREAD`, `SINGLE_MODE_THREAD`, `UNKNOWN` | Triggered when when view in InAppChat is changed.                        |
| `inAppChat.configurationSynced`           |                                                                                                                               | Triggered when chat configuration is synchronized. (Note: Android only)  |
| `inAppChat.livechatRegistrationIdUpdated` | Livechat registration id                                                                                                      | Triggered when livechat registration id is updated. (Note: Android only) |
| `inAppChat.availabilityUpdated`           | Boolean telling if chat is available                                                                                          | Triggered when chat availability is updated.                             |

Library events can be subscribed on using the following code snippet:

```dart
import 'package:infobip_mobilemessaging/models/library_event.dart';

InfobipMobilemessaging.on(
    LibraryEvent.'<event name>',
    (event) => {
        print('Event received: ' + event.toString());
    });
```

# Sending attachments
We've added sending attachments support, more info in [iOS SDK docs](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments), [Android SDK docs](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#sending)

# Attachments preview

For saving attachments to photo library you will need to add additional permissions

* [More info about iOS permissions](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)
* [More info about Android permissions](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#preview)

# Supported attachment types
* [Supported attachment types for iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#supported-attachment-types)
* [Supported attachment types for Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#supported-types)

# Changing localization
The predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompt) by default are localized using system locale setting, but can be easily changed providing your locale string with the following formats: "es_ES", "es-ES", "es".
```dart
InfobipMobilemessaging.setLanguage("es");
```

# Sending Contextual Data
It is possible to send contextual data / metadata to Infobip’s Inbox (formerly Conversations) via the Mobile Messaging SDK. Data can be sent several times but only last sent data are stored in conversation. Every sent data will overwrite the previously sent contextual data.

There are two possible scenarios:

1. Contextual data is sent **before chat is present and loaded**. Mobile Messaging SDK stores the data and automatically sends it once the chat is loaded.
2. Contextual data is sent when **chat is present and loaded**. In a single thread, the data will be sent to an open conversation. In [multi-thread](#multiple-chat-threads), LiveChat widget tracks a list of open conversations, and based on the strategy, it will either send it to a currently `ACTIVE` conversation or `ALL` conversations.

### Multi-thread strategy
In-app chat supports having [multiple conversations](#multiple-chat-threads) between an agent and a customer. Considering this, Mobile Messaging SDK needs to know to which conversations send contextual data:
- `ACTIVE` - sends metadata to a currently active conversation
- `ALL` - sends metadata to all non-closed conversations between an agent and a customer (This field has no impact in case of a single-thread LiveChat widget.)
- `ALL_PLUS_NEW` -  sends metadata to all non-closed conversations for the widget and to any newly created conversations within the current session. If you send an event of a different type in the same session after using  `ALL_PLUS_NEW`, it will override the previous metadata settings, and newly created chats will no longer receive metadata from the earlier usage of  `ALL_PLUS_NEW`.

Mobile Messaging SDK function to send contextual data has two parameters:
1. The mandatory data, sent as string, in a format of JavaScript objects and values (for guidance, it must be accepted by JSON.stringify())
2. A multithread strategy, possible values are:
  - `ChatMultithreadStrategies.all` = metadata sent to all non-closed conversations for a widget
  - `ChatMultithreadStrategies.active` = metadata sent to active only conversation for a widget
  - `ChatMultithreadStrategies.allPlusNew` = metadata sent to all non-closed and new conversations.

Usage:

```dart
InfobipMobilemessaging.sendContextualDataWithStrategy("{ exampleKey: 'InAppChat Metadata Value Example' }", ChatMultithreadStrategies.active);
```

> ### Note:
> If you use [In-app chat view](#display-in-app-chat-view) you must use `ChatViewController` [public function](#chatviewcontroller-public-functions) to send contextual data.

# Multiple chat threads

Default [LiveChat widget](https://portal.infobip.com/apps/livechat/widgets) works with single chat thread, one customer can only have one single open conversation. But the [LiveChat widget settings page](https://www.infobip.com/docs/live-chat/getting-started#multithreading-web-widget) offers option to enable multiple chat threads.

<center><img src="images/InAppChatMultithread.png" alt="Multithread setting" width="400"></center>

When the setting above is enabled, the In-app chat UI will automatically offer in mobile:

- A list (initially empty) of all the unsolved conversation threads the user has opened.
- A button to "Start new chat" thread.
- A navigation to each specific conversation thread, to open particular chat view tap on conversation thread in the list.

<center><img src="images/InAppChatNewDesignThreadsList.png" alt="Threads list" height="400"></center>

The functionality for multiple chat threads works out of the box: there is no need for extra implementation in the mobile integrator's side.

# Authenticated chat

It is possible to authenticate a user before accessing the In-app chat, given you have enabled this feature in the LiveChat widget.
<center><img src="images/InAppChatJwt.png" alt="Livechat widget JWT authentication setup" width="400"></center>

The authentication is accomplished by combining the Mobile Messaging SDK [personalization](Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) method with a JWT (JSON Web Token). The token needs to be generated by your end. For more details, see [instructions](https://www.infobip.com/docs/live-chat/user-types#personalization-token-generator-code-examples-enable-authenticated-customers)).

The authentication will use a unique identifier for your user, that can be an email address, a phone number, or an external identifier. It is crucial for this identifier to be valid, and to match the identity defined in the `userIdentity` you passed in Mobile Messaging SDK [personalization](Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) call - there will be an authentication error otherwise.

> ### Note:
> We highly recommend to visit [JWT payload structure table](https://www.infobip.com/docs/live-chat/users-and-authentication#generate-the-personalization-token-web-authentication) and follow the description for each field.

Mobile messaging provides `setChatJwtProvider()` method to give In-app chat the ability to authenticate users. Method's first argument - `jwtProvider` is a callback function that returns a JSON Web
Token (JWT) used for chat authentication. It supports **asynchronous** approach:

```dart
await InfobipMobilemessaging.setChatJwtProvider(
 () async => await getChatToken(),
 (Object error) { handleError(error); }
);
```

Note: `jwtProvider` callback argument may be invoked multiple times during the widget's lifecycle due to events such as screen orientation changes or network reconnections. **It is essential to supply a fresh, new, valid JWT on each invocation.**

# Handle chat errors

You can handle chat-related errors by setting exception handler before [showing the chat screen](#display-in-app-chat-screen).

**Typical use cases:**
- **User Notifications:** Show friendly error messages if chat fails to load or send.
- **Error Logging:** Report errors to remote logging services for monitoring.
- **Fallback Actions:** Redirect users to alternative support channels if chat is unavailable.

## Error types

The In-app chat SDK displays three types of errors to users:

1. **Full Screen Error** - Displayed as a full-screen view when the chat fails to load completely. Users can tap a "Refresh" button to retry loading the chat.
    - **Behavior:** This error is fully handled by the In-app chat SDK and will always be displayed when a critical loading failure occurs.

2. **Network Connection Error** - Displayed as a warning banner when the device loses internet connectivity.
    - **Behavior:** This error is shown by the default error handler.
    - **Customization:** You can use a custom exception handler to handle network errors yourself (the banner will not be shown)

3. **Chat Error Banner** - Displayed as a banner for chat operation errors such as message send failures, API errors, or other non-critical issues.
    - **Behavior:** This error is shown by the default error handler.
    - **Customization:** You can use a custom exception handler to handle chat errors yourself (the banner will not be shown)

<p align="center">
  <img src="images/InAppChatNewDesignFullScreenError.png" alt="Full Screen Error" width="200"/>
  <img src="images/InAppChatNewDesignNetworkError.png" alt="Network Connection Error" width="200"/>
  <img src="images/InAppChatNewDesignSnackbarError.png" alt="Chat Error Banner" width="200"/>
</p>

## Setting a custom exception handler

```dart
await InfobipMobilemessaging.setChatExceptionHandler((ChatException exception) async {
  //Your error handling logic
  print('Received chat exception: $exception.');
}, (error) {
  print('Could not set exception handler.');
});
InfobipMobilemessaging.showChat();
```

# Voice and video calls

A chat user can receive voice and video calls, triggered by [Infobip Inbox](https://www.infobip.com/docs/inbox) agents, if your account and mobile app are properly configured for WebRTC. In order to apply the needed setup, please follow the guide and instructions of our [WebRTCUI component](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/webrtc-calls-and-ui).

# In-app chat UI

In-app chat supports two UI designs. The active design is selected in the LiveChat widget configuration on the [Infobip Portal](https://portal.infobip.com/apps/livechat/widgets):

1. [**New design**](#new-design) - the modern design aligned with the LiveChat widget. Its colors are controlled by the widget configuration and the selected UI mode.
2. [**Legacy design**](#legacy-design) - the original design with custom native styles and named widget themes. The legacy design and its customization APIs are **deprecated** and remain available only to support migration.

> ### Warning:
> The legacy design is deprecated. Use the [new design](#new-design) for new integrations and migrate existing customizations when possible. The `setUIMode()` API controls the new design's color mode; it does not enable or disable the new design.

| New design - dark                                                            | New design - light                                                        | Legacy design                                                     |
|------------------------------------------------------------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------|
| <img src="images/InAppChatNewDesignDark.png" alt="New design dark UI mode"/> | <img src="images/InAppChatNewDesign.png" alt="New design light UI mode"/> | <img src="images/InAppChatLegacyDesign.png" alt="Legacy design"/> |

## New design

The new design is available starting with Flutter plugin version **11.1.0**.

The new design provides a modern appearance shared by the native In-app chat components and the LiveChat widget.

To keep using the legacy design, leave your app code and widget settings as they are.

To switch to the new design, update the plugin to a supported version and enable **Use new widget design** under **Appearance** on the [Live Chat widget setup page](https://portal.infobip.com/apps/livechat/widgets). Configure the primary colors for its light and dark appearances in the same place.

### Set the UI mode

Use `setUIMode()` to select the In-app chat color mode. On **Android**, call this method after SDK initialization and **before** opening chat. It sets the mode for chat screens opened later, but does not update an already displayed chat. On **iOS**, it also updates the current chat.

- `ChatUIMode.light` - always use the light appearance.
- `ChatUIMode.dark` - always use the dark appearance.
- `ChatUIMode.auto` - follow the device's current system appearance.

Set the mode before opening the chat:

```dart
import 'package:infobip_mobilemessaging/infobip_mobilemessaging.dart';
import 'package:infobip_mobilemessaging/models/chat/chat_ui_mode.dart';

await InfobipMobilemessaging.setUIMode(ChatUIMode.dark);
await InfobipMobilemessaging.showChat();
```

To return to the system appearance, set `ChatUIMode.auto`:

```dart
await InfobipMobilemessaging.setUIMode(ChatUIMode.auto);
```

## Legacy design

> ### Deprecated:
> The legacy design and its customization APIs, including `setChatCustomization()` and `setWidgetTheme()`, are deprecated. Use the [new design](#new-design) together with `setUIMode()` instead.

The customization APIs and named widget themes below are retained temporarily for existing integrations. They do not enable the new design. `ChatViewController.setWidgetTheme()` selects a named legacy widget theme; it does not select the design.

### Customize In-app chat
You can define your own custom appearance for the chat view by sending an instance of `ChatCustomization` in the method `InfobipMobilemessaging.setChatCustomization();`. Call this method before loading the chat, once our SDK has been initialised, for the changes to be applied.
We offer an example on chat customization in the [example application](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/How-to-start-Example-app).

#### ChatCustomization fields
- Status bar
    - `chatStatusBarBackgroundColor` -- in hex format, status bar background color, Android only
    - `chatStatusBarIconsColorMode` -- one of `dark` or `light`, status bar icon color mode, Android only
- Toolbar
    - `chatToolbar` -- a [ToolbarCustomization](#toolbarcustomization-fields) instance, used in the chat screen
    - `attachmentPreviewToolbar` -- a [ToolbarCustomization](#toolbarcustomization-fields) instance, used in the attachment preview screen
    - `attachmentPreviewToolbarSaveMenuItemIcon` -- icon resource (path to file) for the Save menu item in the attachment preview toolbar, Android only
    - `attachmentPreviewToolbarMenuItemsIconTint` -- in hex format, tint color of attachment preview toolbar menu item icons
- Network Connection Error (displayed as a banner when the internet connection is lost)
    - `networkErrorText` -- network connection error text
    - `networkErrorTextColor` -- in hex format, network connection error text color
    - `networkErrorTextAppearance` -- text appearance for network connection error text, Android only
    - `networkErrorLabelBackgroundColor` -- in hex format, network connection error background color
    - `networkErrorIcon` -- Android only. Icon resource (path to file) for the network connection error
    - `networkErrorIconTint` -- Android only. In hex format, tint color of the network connection error icon
- Chat Error Banner (displayed for chat operation errors like message send failures)
    - `chatBannerErrorTextColor` -- in hex format, chat error banner text color
    - `chatBannerErrorTextAppearance` -- text appearance for chat error banner text, Android only
    - `chatBannerErrorBackgroundColor` -- in hex format, chat error banner background color
    - `chatBannerErrorIcon` -- Android only. Icon resource (path to file) for the chat error banner
    - `chatBannerErrorIconTint` -- Android only. In hex format, tint color of the chat error banner icon
- Full Screen Error (displayed when chat fails to load completely)
    - `chatFullScreenErrorTitleText` -- full screen error title text
    - `chatFullScreenErrorTitleTextColor` -- in hex format, full screen error title text color
    - `chatFullScreenErrorTitleTextAppearance` -- text appearance for full screen error title text, Android only
    - `chatFullScreenErrorDescriptionText` -- full screen error description text
    - `chatFullScreenErrorDescriptionTextColor` -- in hex format, full screen error description text color
    - `chatFullScreenErrorDescriptionTextAppearance` -- text appearance for full screen error description text, Android only
    - `chatFullScreenErrorBackgroundColor` -- in hex format, full screen error background color
    - `chatFullScreenErrorIcon` -- icon resource (path to file) for the full screen error
    - `chatFullScreenErrorIconTint` -- in hex format, tint color of the full screen error icon
    - `chatFullScreenErrorRefreshButtonText` -- full screen error refresh button text
    - `chatFullScreenErrorRefreshButtonTextColor` -- in hex format, full screen error refresh button text color
    - `chatFullScreenErrorRefreshButtonVisible` -- whether the full screen error refresh button is visible
- Chat
    - `chatBackgroundColor` -- in hex format, chat background color
    - `chatProgressBarColor` -- in hex format, chat loading progress bar color
- Input
    - `chatInputTextAppearance` -- text appearance for chat input text
    - `chatInputTextColor` -- in hex format, chat input text color
    - `chatInputBackgroundColor` -- in hex format, chat input background color
    - `chatInputHintText` -- chat input hint text (placeholder)
    - `chatInputHintTextColor` -- in hex format, chat input hint text color
    - `chatInputAttachmentIcon` -- icon resource (path to file) for the chat input attachment button
    - `chatInputAttachmentIconTint` -- in hex format, tint color of the chat input attachment button icon
    - `chatInputAttachmentDisabledIconTint` -- in hex format, tint color of the disabled chat input attachment button icon
    - `chatInputAttachmentBackgroundDrawable` -- drawable resource (path to file) for the chat input attachment button background
    - `chatInputAttachmentBackgroundColor` -- in hex format, background color of the chat input attachment button
    - `chatInputSendIcon` -- icon resource (path to file) for the chat input send button
    - `chatInputSendIconTint` -- in hex format, tint color of the chat input send button icon
    - `chatInputSendDisabledIconTint` -- in hex format, tint color of the disabled chat input send button icon
    - `chatInputSendBackgroundDrawable` -- drawable resource (path to file) for the chat input send button background
    - `chatInputSendBackgroundColor` -- in hex format, background color of the chat input send button
    - `chatInputSeparatorLineColor` -- in hex format, separator line color between the chat and the chat input
    - `chatInputSeparatorLineVisible` -- whether the separator line between the chat and the chat input is visible
    - `chatInputCursorColor` -- in hex format, chat input cursor color
    - `chatInputCharCounterTextAppearance` -- text appearance for the chat input character counter (Android only)
    - `chatInputCharCounterDefaultColor` -- in hex format, chat input character counter color when the character count is within the limit
    - `chatInputCharCounterAlertColor` -- in hex format, chat input character counter color when the character count exceeds the limit
    - `shouldHandleKeyboardAppearance` -- iOS only. Whether keyboard appearance is handled by the native chat input (`true`) or by Flutter (`false`). Defaults to `true`. In general, calls to `showChat()` should keep this enabled, while `ChatView()` should have it disabled.

#### ToolbarCustomization fields
- `backgroundColor` -- in hex format, toolbar background color
- `navigationIcon` -- icon resource (path to file) for the navigation button
- `navigationIconTint` -- in hex format, navigation icon tint color
- `titleTextAppearance` -- text appearance for the toolbar title
- `titleTextColor` -- in hex format, toolbar title text color
- `titleText` -- toolbar title text
- `titleCentered` -- whether the toolbar title is centered
- `subtitleTextAppearance` -- text appearance for the toolbar subtitle, Android only
- `subtitleTextColor` -- in hex format, toolbar subtitle text color, Android only
- `subtitleText` -- toolbar subtitle text, Android only
- `subtitleCentered` -- whether the toolbar subtitle is centered, Android only

Note: Same style can be achieved in an xml format of android styles. Define your own [theme](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#theme).

#### Livechat widget theme

Livechat widget themes are defined on the [Live chat widget setup page](https://portal.infobip.com/apps/livechat/widgets) on Infobip Portal. You can define multiple custom themes and customize various widget attributes, read [Livechat documentation](https://www.infobip.com/docs/live-chat/widget-customization) to get information about all possible widget customization options.

To set Livechat theme in In-app chat you must:
1. Define the name and values of your theme(s) in a JSON format, under widget section _Theme_ -> _Advanced Customization_, in Infobip Portal.
2. Once you know the names of your themes, use the deprecated `InfobipMobilemessaging.setWidgetTheme('themeName')` API to select one for the legacy design while migrating.

# Troubleshooting

If you face any issue using the chat, specially on the first time integration, we encourage to try your application code/certificates in our Example application, as this may give you a hint of potential mistakes. An example of the most common issues our integrators face:

1. I get in the logs an error about no push registration id.

Please re-check the [quick start guide](https://github.com/infobip/mobile-messaging-flutter-plugin#quick-start-guide) and the steps mentioned above. For iOS, specially [the part](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/I-don't-receive-push-notifications) about the difference between Sandbox and Production environments, and how they need different p12 files uploaded to Infobip's web portal for Apple push notification's to work.

2. How does a chat push notification open a particular chat thread?

See [Handle notification taps](#handle-notification-taps) for automatic navigation and the `notificationTapped` event.

3. The chat content appears blank, and the text input fields is disabled.

There are many reasons for the chat not working: from incorrect codes/ids in your setup, to badly defined livechat widget in Infobip's web portal. Usually, the console logs (if you enabled debug logs in our SDK) will give you a hint of the issue, and re-checking this guide, or comparing with our Example, should be enough to successfully integrate InAppChat. But if the issue continues, don't exitate to contact our support or ask for help here in our repository's [Issues section](https://github.com/infobip/mobile-messaging-flutter-plugin/issues).

4. I have all the setup correct, but the chat is still blank and disabled.

Please confirm, within the security and authentication (last) section of your widget setup (in Infobip's web portal), if "Mobile app customer authentication - Authenticate users on mobile using JSON Web Token" is enabled. If you enabled it by mistake, disable it. If you want to authenticate mobile users, make sure you are sending a correct JSON Web Token (otherwise, similar to the point #1, the chat will remain disabled).

