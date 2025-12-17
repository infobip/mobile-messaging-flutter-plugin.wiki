# How to enable logging

To enable logging, set the `logging: true` parameter at the top level of your initialization configuration. This feature is available for both iOS and Android platforms and allows you to view native platform logs directly in your Flutter console.

## Configuration

Add the `logging` parameter at the root level of your configuration object:

```dart
InfobipMobilemessaging.init(Configuration(
    applicationCode: '<Your Application Code>',
    logging: true,
    iosSettings: IOSSettings(
        // iOS specific configuration
    ),
    androidSettings: AndroidSettings(
        // Android specific configuration
    ),
));
```

See the complete example in the [Example App](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/lib/main.dart).

## How it works

When logging is enabled:
- Native SDK logs from both iOS and Android are automatically forwarded to the Flutter console
- Platform native logs are displayed using [`developer.log()`](https://docs.flutter.dev/testing/code-debugging#example-1)

## Platform-specific behavior

### iOS
- Logs appear in both Xcode console and Flutter console when logging is enabled

### Android
- When enabled, logs appear in Flutter console, otherwise you can find logs in Android Logcat

