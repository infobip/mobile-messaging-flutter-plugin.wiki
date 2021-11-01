## Table of contents
- [Terminology](#terminology)
- [Installation](#installation)
    * [Enabling/disabling push registration](#enablingdisabling-push-registration)
    * [Setting installation as primary](#setting-installation-as-primary)
- [User](#user)
    * [Personalization: phone numbers, emails and external user ID](#personalization-phone-numbers-emails-and-external-user-id)
        + [External User ID](#external-user-id)
        + [Depersonalization](#depersonalization)
        + [Personalize with force depersonalization](#personalize-with-force-depersonalization)
    * [Standard attributes](#standard-attributes)

## Terminology

Mobile Messaging SDK employs specific terms in order to address different type of information that you can synchronize towards Infobip Platform. You will see `User` and `Installation` terms in the SDK similarly to what you can see at [People section](https://portal.infobip.com/people/people) at Infobip Portal.

<center><img src="https://github.com/infobip/mobile-messaging-react-native-plugin/wiki/images/UserAndInstallation.png" alt="Seaching for user profile"></center>

* `Installation` is a specific installation of your application. You can see it as `Mobile App Messaging (Push Notifications)` destination under "Contact Information" tab of a user profile. A single user can have zero or more installations of different applications. You can change some specific settings of each installation of a user, add `Custom attributes` to it or do a remote `Logout` of a specific installation.
* `User` represents a single person profile with `Standard attributes`, `Custom attributes` and `Tags` which you can set via the SDK.

Both user and installation objects are initialized once Mobile Messaging SDK is successfully started.

## Installation
`Installation` is a specific installation (or instance) of your application on a user's device. One user can have multiple installations.
You can get current installation details from server:
```dart
var installation = await InfobipMobilemessaging.fetchInstallation();
```

### Enabling/disabling push registration
You can temporarily "disable" your installation if you don't want to receive push notifications:
```dart
InfobipMobilemessaging.saveInstallation(Installation(isPushRegistrationEnabled: false));
```

### Setting installation as primary
Since a single user profile on Infobip Portal can have one or more mobile devices with the application installed,y ou might want to mark one of such devices as a primary device and send push messages only to this device (i.e. receive bank authorization codes only on one device). For this particular use-case and other similar use-cases you can use APIs provided by Mobile Messaging SDK.
```dart
InfobipMobilemessaging.saveInstallation(Installation(isPrimaryDevice: true));
```

You can set/reset primary setting for any other installation of a current user:
```dart
var pushRegId = '< Push Registration ID of another installation >';
InfobipMobilemessaging.setInstallationAsPrimary(InstallationPrimary(pushRegistrationId: pushRegId, primary: true));
```

## User
You can provide additional user's data to the server, so that you will be able to send personalised targeted messages to exact user and have other nice features. Library supports a set of predefined attributes as well as custom ones.

You can always get current user data from server via the SDK API. The request produce an HTTP call, so make sure to handle failures if any.
```dart
var userData = await InfobipMobilemessaging.fetchUser();
```

### Personalization: phone numbers, emails and external user ID
Each user can have `Phone numbers`, `Emails` and `External user ID`. These fields are unique identifiers of a user profile on Infobip platform and provide capability to **personalize** any app installation with a user profile. The platform provides data grouping functions based on these parameters. For example, if two installations of a particular app will try to save the same `Phone number`, then both of them will be collected under a single user. `Phone number`, `Email` and `External user ID` are also widely used when targeting users with messages across different channels via Infobip platform.

Following restrictions apply:

* Phone number: string, https://en.wikipedia.org/wiki/E.164, i.e. `"79210000000"`)
* Email: string, format described in https://tools.ietf.org/html/rfc2822, i.e. `"user@mail.com"`)
* External User Id: any string, except any form of "null", "Null", "NULL" etc are not supported and would be considered as JSON ```null```

```dart
var user = UserData(
    phones: ['79210000000'],
    emails: ['john.doe@infobip.com'],
    externalUserId: 'extID');
InfobipMobilemessaging.saveUser(user);
```

Please note that `saveUser()` may return a `USER_MERGE_INTERRUPTED` error in case you provided already existing Phone number, Email or External User Id that are already taken by another existing user profile, in other words, installation with particular phone/email/externalUserId personalized with a user profile. If you really want to personalize the app installation with another existing user, i.e. merge current user with another one, please use our Personalize API:
```dart
val user = UserIdentity(
    phones: ['79210000000'],
    emails: ['john.doe@infobip.com'],
    externalUserId: 'extID');
InfobipMobilemessaging.personalize(user, userAttributes: null, forceDepersonalize: false);
```

#### External User ID
You can use External User ID to uniquely target your user. External User ID is meant to be an ID of a user in an external (non-Infobip) service. It can be any string and can be shared across different instances of your app, so that a user with multiple devices can still be targeted as a single user of your app. **Notice:** for ```externalUserId``` any string values such as "null", "Null" or "NULL" are not supported and would be considered as JSON ```null```

#### Depersonalization
You can `depersonalize` current installation to detach it from current user profile so that the user won't receive messages when targeted by any person attribute:
```dart
InfobipMobilemessaging.depersonalize();
```

You also can depersonalize any installation that is personalized with the current user:
```dart
var pushRegId: String = < push reg id of another installation of user >
InfobipMobilemessaging.depersonalizeInstallation(pushRegId)
```

**Q: When should I log out my users?**
**A: Application users can (and probably should) be logged out if the app meets all the following conditions:**
* you leverage user attributes functionality
* your application has "log out"/"sign out" feature
* you don't want a newly logged in (signed up) user to be targeted by other user's data (such as phone numbers, first name, custom attributes etc.) and receive personalized messages
* you want logged out (signed out) user to still receive broadcast notifications (if not, you need to [disable push registration](#enabling-disabling-push-registration))

#### Personalize with force depersonalization
If you want previous personalization to be reset, in other words, you want current users other installations to depersonalized, provide a special argument `forceDepersonalize`:
```dart
val user = UserIdentity(
    phones: ['79210000000'],
    emails: ['john.doe@infobip.com'],
    externalUserId: 'extID');
InfobipMobilemessaging.personalize(user, userAttributes: null, forceDepersonalize: true);
```

### Standard attributes
You can set different standard attributes of a user, such as `First name`, `Last name`, `Birthday` etc.:
```dart
var user = UserData(
    firstName: 'John',
    lastName: 'Doe',
    birthday: '1968-02-10');
InfobipMobilemessaging.saveUser(user);
```