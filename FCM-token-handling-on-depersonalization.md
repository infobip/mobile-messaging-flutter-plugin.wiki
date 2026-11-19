# FCM token handling on depersonalization

On Android, set `AndroidSettings.appManagedFcmTokenLifecycle` to `true` to let your application manage FCM token deletion and renewal during depersonalization and repersonalization.

```dart
import 'package:infobip_mobilemessaging/infobip_mobilemessaging.dart';
import 'package:infobip_mobilemessaging/models/configurations/configuration.dart';

await InfobipMobilemessaging.init(
  Configuration(
    applicationCode: 'your-application-code',
    androidSettings: AndroidSettings(
      appManagedFcmTokenLifecycle: true,
    ),
  ),
);
```

This setting is Android-only and defaults to `false`. Passing `null` or omitting it also uses the SDK-managed behavior. The value is applied on every `init()` call.

For token lifecycle behavior and application responsibilities, see the native Android SDK guide: [FCM token handling on depersonalization](https://github.com/infobip/mobile-messaging-sdk-android/wiki/FCM-token-handling-on-depersonalization).
