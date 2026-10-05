This page describes one of the approaches of handling deep links in your app.
It uses references to Example app, to configure it for your applicationCode use [How to start Example app](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/How-to-start-Example-app).

- [How to send deep link over push message](#How-to-send-deep-link-over-push-message)
- [Example of the code implementation](#Example-of-the-code-implementation)

# How to send deep link over push message

First you will need to identify the schema for your deep link, usually it is reverse DNS notation:
`com.infobip.mobilemessaging://deeplink/`. And also define screens that you want to open as part of deep link such as `screen_one`, `screen_two`. And then it will be possible to send deep link over push message or in-app message and to handle `notificationTapped` and `actionTapped` events.

To send message with `deeplink` parameter you can use [Portal](https://portal.infobip.com/broadcast/) or [HTTP API](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications), ask your account manager in case of further questions. For our example deep link parameter will be following `com.infobip.mobilemessaging://deeplink/screen_one`

# Example of the code implementation

## Create screens, which will be opened by the deeplink
In the Example app 2 simple screens for the deeplink testing created, you can check them:
[screen_one.dart](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/lib/screens/screen_two.dart)
These screens are added to the `routes` in [page.dart](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/lib/widgets/page.dart)
```dart
//define application pages and routes to them
final pages = [
  Page(
    name: 'Personalize',
    route: '/signin_http',
    builder: (context) => SignInHttpDemo(),
  ),
  Page(
    name: 'screen_one',
    route: '/screen_one',
    builder: (context) => ScreenOneDemo(),
  ),
  Page(
    name: 'screen_two',
    route: '/screen_two',
    builder: (context) => ScreenTwoDemo(),
  )
];

...

Widget build(BuildContext context) {
  return MaterialApp(
    title: 'Form Samples',
    //build routes for the pages
    routes: Map.fromEntries(pages.map((d) => MapEntry(d.route, d.builder))),
    home: HomePage(),
    navigatorKey: navigatorKey,
    ...
  );
```

## Implement deeplinks handling method
In the Example app `handleDeeplinkEvent` method is implemented in [homepage.dart](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/lib/screens/homepage.dart) 

```dart
void _handleDeeplinkEvent(Message message) {
  final deeplink = message.deeplink?.trim();
  if (deeplink == null || deeplink.isEmpty) {
    return;
  }
  // the deeplink comes from the message payload, never let a malformed value throw inside the event callback
  // (Uri.tryParse() alone is not enough: an invalid percent-escape throws later, when path segments are decoded)
  final List<String> pathSegments;
  try {
    pathSegments = Uri.parse(deeplink).pathSegments;
  } on FormatException {
    return;
  }
  //taking non empty path segments from Url
  for (var pathSegment in pathSegments) {
    //opening the desired screen by using navigatorKey
    navigatorKey.currentState?.pushNamed('/$pathSegment');
  }
}
```

## Handle deeplink on `notificationTapped` and `actionTapped` events.
Depending on what the user taps, the `message` with the `deeplink` is delivered through one of two different events, so **both** need to be handled:

| Event                | Triggered by                                                                                                                              |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `notificationTapped` | Tap on a push notification, tap on a banner in-app message                                                                                |
| `actionTapped`       | Tap on an action button of an [interactive notification](Interactive-notifications), tap on the primary button of a popup / fullscreen in-app message |

> If only one of the events is handled, a deep link delivered through the other one will reach the app but never be acted upon.

```dart
InfobipMobilemessaging.on(LibraryEvent.notificationTapped, _handleDeeplinkEvent);
InfobipMobilemessaging.on(LibraryEvent.actionTapped, _handleDeeplinkEvent);
```
Don't forget to unregister from the events when the handler is no longer needed.
```dart
InfobipMobilemessaging.unregister(LibraryEvent.notificationTapped, _handleDeeplinkEvent);
InfobipMobilemessaging.unregister(LibraryEvent.actionTapped, _handleDeeplinkEvent);
```

## Handle application opening by the deeplink

### Register iOS application for custom URL scheme as described [here](https://flutter.dev/docs/development/ui/navigation/deep-linking#enable-deep-linking-on-ios)

In provided example iOS application is registered for `com.infobip.mobilemessaging` scheme. Check project by opening [Runner.xcworkspace](https://github.com/infobip/mobile-messaging-flutter-plugin/tree/main/example/ios/Runner.xcworkspace) in Xcode, other changes are in [Info.plist](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/ios/Runner/Info.plist)

### Register Android application for custom URL scheme as described [here](https://flutter.dev/docs/development/ui/navigation/deep-linking#enable-deep-linking-on-android)

In provided example Android application is registered for `com.infobip.mobilemessaging` scheme. Check it by opening [AndroidManifest.xml](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/android/app/src/main/AndroidManifest.xml)

Full source code can be found in [example application](https://github.com/infobip/mobile-messaging-flutter-plugin/tree/main/example).
It can be tested on Android by calling the following code from command line:
```
adb shell am start -a android.intent.action.VIEW -c android.intent.category BROWSABLE -d "http://com.infobip.mobilemessaging/screen_one"
```
for iOS just open link `customscheme://com.infobip.mobilemessaging/screen_one` in a browser.
