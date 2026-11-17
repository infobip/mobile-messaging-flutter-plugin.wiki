Mobile Messaging SDK has several options to provide different levels of users privacy for your application. The settings are represented by `PrivacySettings` object and may be set up as follows:

```dart
await InfobipMobilemessaging.init(Configuration(
    applicationCode: ...,
    inAppChatEnabled: true,
    iosSettings: IOSSettings(
        notificationTypes: ['alert', 'badge', 'sound'],
        forceCleanup: false),
    privacySettings: PrivacySettings(
        carrierInfoSendingDisabled: true,
        userDataPersistingDisabled: true,
        systemInfoSendingDisabled: true,
    ),
    ));
...
```

- `carrierInfoSendingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be sending the carrier information to the server. Default value is `false`.
- `systemInfoSendingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be sending the system information such as OS version, device model, application version to the server. Default value is `false`.
- `userDataPersistingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be persisting the [User Data](Users-and-installations#user) locally. Persisting user data locally gives you quick access to the data and eliminates a need to implement the persistent storage yourself. Default value is `false`.

### Removing Logs in Production
To prevent potential data leakage through logs in production builds, don't enable `logging` in production and consider removing log statements from Android release builds. See [How to enable logging](How-to-enable-logging#production-builds).

### Runtime Application Protection
The Mobile Messaging SDK does not provide hooking, rooting or jailbreak detection, this is the responsibility of the application as a whole. For additional security, consider implementing runtime application protection measures (e.g. using third-party Flutter or native app protection libraries) to prevent unauthorized runtime manipulation of your application.
