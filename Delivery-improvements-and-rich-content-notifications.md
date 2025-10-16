- [Setting up iOS part](#setting-up-ios-part)
  - [Requirements](#requirements)
  - [Setting up App Group ID for an App ID](#setting-up-app-group-id-for-an-app-id)
  - [Setting up Xcode project](#setting-up-xcode-project)
  - [Troubleshooting and Customising Push Notification Content](#troubleshooting-and-customising-push-notification-content)
- [Sending content](#Sending-content)
- [Receiving on Android](#Receiving-on-Android)
- [Receiving on iOS](#Receiving-on-iOS)

## Setting up iOS part

With the new iOS 10 you can attach a static or animated (GIF) image (see [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) for more details), or even a video to push notifications as well as modify the notification content prior to show it to the user. But what is more important for us is that with the Notification Service Extensions we can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.

## Requirements

* Ruby 2.3.8 to run "mmine" command.
* iOS deployment target not lower than 13.0

### Setting up App Group ID for an App ID

As a prerequisite, you need to register a new App Group with a unique **App Group Id** on this site: https://developer.apple.com/account/ios/identifier/applicationGroup. The App Group is needed for your application and notification extension to exchange important data via shared data container, remember this ID for further integration steps.

### Setting up Xcode project

1. Install and run Ruby Gem [mmine](https://rubygems.org/gems/mmine/versions/0.12.0), passing appropriate parameters:
    
    ```bash
    $ sudo gem install mmine
    $ mmine integrate \
    --application-code <your Push Application Code from Infobip portal> \
    --project <absolute path to your Xcode project (.xcodeproj file)> \
    --app-group <your App Group Id from previous section> \
    --target <name of your projects main target> \
    ```
    This tool will automatically integrate Mobile Messaging Notification Extension into your Xcode project. Your Application Code will be automatically injected into `NotificationService.swift` source file as a hardcoded string parameter for `MobileMessagingNotificationServiceExtension.startWithApplicationCode(_)` method call.

2. Add settings for `MobileMessagingNotificationExtension` target to your Podfile as follows:

    ```ruby
    target 'YourProjectsMainTarget' do
        ...
         
        target 'MobileMessagingNotificationExtension' do
            inherit! :search_paths
        end
    end
    ```

3. Run `pod update` from Terminal, from the `ios` folder

### Troubleshooting and Customising Push Notification Content
 * Check article for native platform - [Notification Service Extension for Rich Notifications and better delivery reporting on iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS)
 * For Notification Service extension, check [Notification Service Extension not displaying images](Notification-Service-Extension-not-displaying-image)

## Sending content

In order to receive media content through Push messages, you need to create a new campaign on Customer portal or [send a message](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) through Push HTTP API

<table class="rich_notif">
<tr>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifCUP.png?raw=true" alt="Rich notification - CUP - step 1"/></td>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifCUP2.png?raw=true" alt="Rich notification - CUP - step 2"/></td>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifCUP3.png?raw=true" alt="Rich notification - CUP - step 3"/></td>
</tr>
</table>

## Receiving on Android

Provided image will be displayed in the notification drawer where default rich notification’s design correlates with OS version. As of API 16 - Jelly Bean, image downloaded from provided URL will be displayed not only in normal view, but also in expanded, big view. 

<table class="image">
<tr>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifAndroid7_1.gif?raw=true" alt="Rich notification - Android 7.1"/></td>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifAndroid4_4.gif?raw=true" alt="Rich notification - Android 4.4"/></td>
</tr>
<caption align="bottom"><b>Preview of rich notifications on Android 7.1 and Android 4.4</b></caption>
</table>

## Receiving on iOS

Provided content will be displayed on devices with iOS 10.+ in the notification center.

<center><img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/RichNotifIos10.gif?raw=true" alt="Rich notification - iOS10"/></center>
