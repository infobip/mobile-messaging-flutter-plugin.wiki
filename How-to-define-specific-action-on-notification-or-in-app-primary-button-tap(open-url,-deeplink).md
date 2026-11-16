Available actions:
* Opening of the external web content in webView
* Opening of the external web content in device browser
* Opening of particular mobile app screen over deeplink

To set up action via [Broadcast](https://portal.infobip.com/broadcast) or [Journeys (formerly Flow)](https://portal.infobip.com/journeys) choose "Mobile Push" channel and specify action button properties:
- Action: Choose from the list
- URL: Provide required URL or deeplink

Also, you can set up action for push or [Mirror push notification](Mirror-push-notifications) using [API](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) by specifying `options.primaryButtonAction`

## Implementation of action handling within the application

### Opening of the external web content in webView

Will be opened automatically without additional coding for both iOS and Android platforms, to customize UI of the view you can use following approaches:

* iOS - provide `webViewSettings` inside `ios` in configuration, while initializing MobileMessaging.
```dart
InfobipMobilemessaging.init(Configuration(
      ...
      iosSettings: (
          ...
          webViewSettings: WebViewSettings(
              title: "Title", //Custom title
              barTintColor: '#ffffff', //Toolbar color
              titleColor: '#000000', //Toolbar title color
              tintColor: '#000000', //Toolbar button color
          ),
      ),
));
```

* Android - could be customized as described in [How to open application webView on message tap?](https://github.com/infobip/mobile-messaging-sdk-android/wiki/How-to-open-application-webView-on-message-tap%3F)

### Opening of the external web content in device browser

Will be opened automatically without additional coding for both iOS and Android platforms

### Opening of particular mobile app screen over deeplink

[How to use "deeplink" to land user to a particular app page?](How-to-use-'deeplink'-to-land-user-to-a-particular-app-page)

## Security

For enhanced security when opening URLs, you can configure trusted domains to restrict which URLs the SDK is allowed to open. See [Trusted Domains Security](Trusted-Domains-Security) for more information.

## Message object

`message` object will contain following fields, depending on action, which is used.
```
message: {
    ...
    browserUrl: <string, url to open in browser>,
    deeplink: <string, deeplink url>,
    webViewUrl: <string, url to display in webView>,
}
```
