Mobile Messaging SDK has several options to provide different levels of users privacy for your application. The settings are represented by `PrivacySettings` object and may be set up as follows:

```dart
await InfobipMobilemessaging.init(Configuration(
    applicationCode: ...,
    inAppChatEnabled: true,
    androidSettings: AndroidSettings(firebaseSenderId: "..."),
    iosSettings: IOSSettings(
        notificationTypes: ["alert", "badge", "sound"],
        forceCleanup: false,
        logging: true),
    privacySettings: PrivacySettings(
        carrierInfoSendingDisabled: true,
        userDataPersistingDisabled: true,
        systemInfoSendingDisabled: true
    ),
    ));
...
```

- `carrierInfoSendingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be sending the carrier information to the server. Default value is `false`.
- `systemInfoSendingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be sending the system information such as OS version, device model, application version to the server. Default value is `false`.
- `userDataPersistingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be persisting the [User Data](Users-and-installations#user) locally. Persisting user data locally gives you quick access to the data and eliminates a need to implement the persistent storage yourself. Default value is `false`.
