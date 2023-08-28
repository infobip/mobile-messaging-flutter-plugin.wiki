## Migration from `1.3.x` to `1.4.x`

If you used customization previously, you will need to replace:
```dart
mobileMessaging.setupiOSChatSettings({
        title: 'Chat title',
        sendButtonColor: '#FF0000',
        navigationBarItemsColor: '#FF0000',
        navigationBarColor: '#FFFF00',
        navigationBarTitleColor: '#FF0000',
})
``` 
with:
```dart
MobileMessaging.setupChatSettings(
	toolbarTitle: 'Chat title',
    sendButtonTintColor: '#FF0000',
    toolbarTintColor: '#FF0000',
    toolbarBackgroundColor: '#FFFF00',
    toolbarTitleColor: '#FF0000',
)
```
this settings will be applied for both platform instead of iOS only.

__Notice__:  If you used Android settings in the styles.xml, they will be overridden by `Mobile Messaging.setup ChatSettings` method. 

## Migration from `0.8.x` to `0.9.x`
Added option to register to `POST_NOTIFICATIONS` [permission for Android 13](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Android-13-Notification-Permission-Handling). 
