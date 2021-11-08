Available actions:
* Opening of the external web content in webView
* Opening of the external web content in device browser
* Opening of particular mobile app screen over deeplink

To define which action to perform on notification tap or on in-app notification primary button tap you can use [API](https://www.infobip.com/docs/api#programmable-communications/mobile-app-messaging/send-single-push-notification) (`notificationOptions.primaryButtonAction` parameter) or [Infobip portal](https://portal.infobip.com/broadcast).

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

[How to use "deeplink" to land user to a particular app page?](How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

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
