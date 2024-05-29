***
**This documentation refers to the plugin versions before 6.0.0 and imperative apply script method. For newer plugin versions and Gradle's Plugin DSL approach, see [this document](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Applying-Firebase-configuration-in-MobileMessaging-Flutter-plugin).**
***

MobileMessaging Flutter plugin supports following ways of applying Firebase configuration:

1. [[Preferable] Using Firebase configuration file (google-services.json)](#option1)
2. [Adding key/values from `google-services.json` to resource strings](#option2)
3. [Providing FirebaseOptions object to `InfobipMobilemessaging.init` method](#option3)

> ### Notice: 
> If you want to switch between types of configuration clean your project first, otherwise you can receive "Duplicate resources" errors.

<a name="option1"></a>
## [Preferable] Using Firebase configuration file (google-services.json)

 1. Add 'com.google.gms:google-services' to `android/build.gradle` file
    ```groovy
         buildscript {
            ...
            dependencies {
                ...
               //Google Services gradle plugin
               classpath 'com.google.gms:google-services:4.3.10'
            }
         }
    ```
 2. Add `apply plugin: 'com.google.gms.google-services'` at the end of your `android/app/build.gradle` in order to apply [Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin)
 3. Setup Firebase for your project if it's not yet and add Firebase configuration file (google-services.json) to the app as described in <a href="https://firebase.google.com/docs/android/setup#add-config-file" target="_blank">`Firebase documentation`</a>. Usually it needs to be added into `android/app` folder.

<a name="option2"></a>
## Adding key/values from `google-services.json` to resource strings

Add key/values from `google-services.json` to resource strings (`app/src/main/res/values/strings.xml`). [Documentation of the Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin) gives the details of how to get these values from `google-services.json` file.

```xml
<resources>
    ...
    <! -- Required -->
    <string name="google_app_id" translatable="false">1:1035469437089:android:73a4fb8297b2cd4f</string>
    <string name="google_api_key" translatable="false">AIzbSyCILMsOuUKwN3qhtxrPq7FFemDJUAXTyZ8</string>
    <string name="project_id" translatable="false">mydemoapp</string>

    <! -- Optional -->
    <string name="gcm_defaultSenderId" translatable="false">1035469437089</string>
    <string name="default_web_client_id" translatable="false">337894902146-e4uksm38sne0bqrj6uvkbo4oiu4hvigl.apps.googleusercontent.com</string>
    <string name="ga_trackingId" translatable="false">UA-65557217-3</string>
    <string name="firebase_database_url" translatable="false">https://example-url.firebaseio.com</string>
    <string name="google_crash_reporting_api_key" translatable="false">AIzbSyCILMsOuUKwN3qhtxrPq7FFemDJUAXTyZ8</string>

</resources>
```
> ### Notice:
> `apply plugin: 'com.google.gms.google-services'` line should be removed from the build.gradle file, if it was added

<a name="option3"></a>
## Providing [FirebaseOptions](https://firebase.google.com/docs/reference/android/com/google/firebase/FirebaseOptions) object to `InfobipMobilemessaging.init` method


[Documentation of the Google Services Gradle Plugin](https://developers.google.com/android/guides/google-services-plugin) gives the details of how to get these values from `google-services.json` file.

```dart
        await InfobipMobilemessaging.init(
          Configuration(
            applicationCode: "Your Application Code",
            inAppChatEnabled: true,
            defaultMessageStorage: true,
            androidSettings: AndroidSettings(
              firebaseOptions: FirebaseOptions(
                  apiKey: "Some-API-Key",
                  applicationId: "1:1234567890:android:abc123",
                  projectId: "project-123ab"),
            ),
            iosSettings: IOSSettings(
                notificationTypes: ["alert", "badge", "sound"],
                forceCleanup: false,
                logging: true),
          ),
        );
```

> ### Notice:
> `apply plugin: 'com.google.gms.google-services'` line should be removed from the build.gradle file, if it was added
