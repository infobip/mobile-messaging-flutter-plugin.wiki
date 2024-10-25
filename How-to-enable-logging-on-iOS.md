To enable logging on iOS parameter `logging: true` in `iosSettings` needs to be provided to initialization configuration, as in the [Example App](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/example/lib/main.dart#L44)

```dart
InfobipMobilemessaging.init(Configuration(
    applicationCode: '<Your Application Code>',
    iosSettings: IOSSettings(
        logging: true,
        notificationTypes: ['alert', 'badge', 'sound'],
        )));
```
