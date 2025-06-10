There are three possible options for user data authorization, which can be selected on the [application profile configuration page](https://portal.infobip.com/apps/mam/profiles).

<div style="text-align: center">
    <img src="images/UserAuthorizationOptions.png" alt="Security settings">
</div>

## Allow all mobile SDK requests

This is the default option. When selected, all API requests the SDK makes will be authorized using the application code.

## Allow only mobile SDK requests with JSON Web Tokens (JWT) authorization

> **Note:** Implementing this option using the Flutter plugin is not yet supported, but will be in a future release.

When this option is selected, certain backend API calls made by the SDK will require authorization with a securely signed JWT.

## Disallow all mobile SDK requests

With this option, it is only possible to modify personal information over [Contact Information API](https://www.infobip.com/docs/api/customer-engagement/people).