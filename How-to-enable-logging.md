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
- Setting `logging: true` installs a logger that forwards native SDK logs to the Xcode and Flutter consoles. Leave logging disabled in production.

### Android
- When logging is enabled, SDK and plugin logs appear in Flutter console, also in release builds.
- When logging is disabled, SDK logs (and, starting with plugin version 10.4.0, plugin logs) are written to Logcat only for debuggable builds, errors are always written.

## Production builds

`logging: true` is intended for development and troubleshooting only, don't enable it in production builds. Logs can contain personal data, tokens or message content.

### Removing logs in production (Android)

To remove log statements from Android release builds completely, add the following rules to `android/app/proguard-rules.pro`:

```
# Remove all Android Log calls
-assumenosideeffects class android.util.Log {
    public static int v(...);
    public static int d(...);
    public static int i(...);
    public static int w(...);
    public static int e(...);
    public static boolean isLoggable(java.lang.String, int);
}

# Remove MobileMessagingLogger calls (Mobile Messaging SDK logs)
-assumenosideeffects class org.infobip.mobile.messaging.logging.MobileMessagingLogger {
    public static void v(...);
    public static void d(...);
    public static void i(...);
    public static void w(...);
    public static void e(...);
    public static java.lang.String objectToPrettyString(...);
}

# Remove FlutterLogger calls (Flutter plugin logs)
-assumenosideeffects class org.infobip.plugins.mobilemessaging.flutter.common.FlutterLogger {
    public static void v(...);
    public static void d(...);
    public static void i(...);
    public static void w(...);
    public static void e(...);
}
```

and make sure the file is used for the release build type in `android/app/build.gradle`:

```groovy
android {
    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

