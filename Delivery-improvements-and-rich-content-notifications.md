- [Setting up iOS part](#setting-up-ios-part)

## Setting up iOS part

With the new iOS 10 you can attach a static or animated (GIF) image (see [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) for more details), or even a video to push notifications as well as modify the notification content prior to show it to the user. But what is more important for us is that with the Notification Service Extensions we can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.

- Follow [this tutorial](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS) to see how to integrate Notification Service Extension. The plugin uses Swift Package Manager, so also follow [the Swift Package Manager steps](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-Swift-Package-Manager#notification-service-extension) (`mmine integrate` with the `--spm` flag).
- For plugin versions below 11.0.0 integrated via CocoaPods (**DEPRECATED**), the CocoaPods steps in the first tutorial apply.
