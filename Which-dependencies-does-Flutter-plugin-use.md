# Which dependencies does Flutter plugin use?

The Infobip Mobile Messaging SDK plugin for Flutter uses various open-source dependencies across Flutter, Android native and iOS native layers. This page lists all dependencies with their respective licenses to provide transparency about what libraries are included when you integrate our plugin.

The plugin is licensed under [Apache License 2.0](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/LICENSE).

## Flutter Dependencies

Flutter dependencies are specified in [`pubspec.yaml`](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/pubspec.yaml):

| Library                                                 | License      | Type     | Links                                                             |
|---------------------------------------------------------|--------------|----------|-------------------------------------------------------------------|
| [Flutter SDK](https://github.com/flutter/flutter)       | BSD-3-Clause | Runtime  | [License](https://github.com/flutter/flutter/blob/master/LICENSE) |
| [collection](https://pub.dev/packages/collection)       | BSD-3-Clause | Runtime  | [License](https://pub.dev/packages/collection/license)            |
| [flutter_lints](https://pub.dev/packages/flutter_lints) | BSD-3-Clause | Dev only | [License](https://pub.dev/packages/flutter_lints/license)         |
| [lints](https://pub.dev/packages/lints)                 | BSD-3-Clause | Dev only | [License](https://pub.dev/packages/lints/license)                 |

## Android Native Dependencies

Android dependencies are specified in [`android/build.gradle`](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/android/build.gradle):

| Library                                                                                               | License    | Links                                                                                              |
|-------------------------------------------------------------------------------------------------------|------------|----------------------------------------------------------------------------------------------------|
| [Android Material Components](https://github.com/material-components/material-components-android)     | Apache 2.0 | [License](https://github.com/material-components/material-components-android/blob/master/LICENSE)  |
| [AndroidX Core](https://mvnrepository.com/artifact/androidx.core/core)                                | Apache 2.0 | [License](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt)                     |
| [AndroidX ExifInterface](https://mvnrepository.com/artifact/androidx.exifinterface/exifinterface)     | Apache 2.0 | [License](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt)                     |
| [AndroidX ViewBinding](https://mvnrepository.com/artifact/androidx.databinding/viewbinding)           | Apache 2.0 | [License](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt)                     |
| [Gson](https://github.com/google/gson)                                                                | Apache 2.0 | [License](https://github.com/google/gson?tab=Apache-2.0-1-ov-file#readme)                          |
| [Infobip Mobile Messaging Android Chat SDK](https://github.com/infobip/mobile-messaging-sdk-android)  | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android Inbox SDK](https://github.com/infobip/mobile-messaging-sdk-android) | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android SDK](https://github.com/infobip/mobile-messaging-sdk-android)       | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android Resources](https://github.com/infobip/mobile-messaging-sdk-android) | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip RTC UI](https://github.com/infobip/infobip-rtc-android) *(optional)*                         | Apache 2.0 | [License](https://github.com/infobip/infobip-rtc-android?tab=Apache-2.0-1-ov-file#readme)          |

## iOS Native Dependencies

iOS dependencies are specified in the Swift Package Manager manifest [`ios/infobip_mobilemessaging/Package.swift`](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/ios/infobip_mobilemessaging/Package.swift):

| Library                                                                          | License      | Links                                                                                           |
|----------------------------------------------------------------------------------|--------------|-------------------------------------------------------------------------------------------------|
| [Flutter](https://github.com/flutter/flutter)                                    | BSD-3-Clause | [License](https://github.com/flutter/flutter/blob/master/LICENSE)                               |
| [MobileMessaging](https://github.com/infobip/mobile-messaging-sdk-ios)           | Apache 2.0   | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [InAppChat](https://github.com/infobip/mobile-messaging-sdk-ios)                 | Apache 2.0   | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [MobileMessagingInbox](https://github.com/infobip/mobile-messaging-sdk-ios)      | Apache 2.0   | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [WebRTCUI](https://github.com/infobip/mobile-messaging-sdk-ios)                  | Apache 2.0   | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE) *(optional)* |

Plugin versions below 11.0.0 also supported CocoaPods (**DEPRECATED**), where the same dependencies were specified in `ios/infobip_mobilemessaging.podspec` as the `MobileMessaging/Core`, `MobileMessaging/InAppChat`, `MobileMessaging/Inbox` and `MobileMessaging/WebRTCUI` pods.

**Note**: The MobileMessaging iOS SDK includes vendored dependencies in its repository. For details about iOS SDK dependencies including the vendor folder, see [Which dependencies does iOS SDK use?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Which-dependencies-does-iOS-SDK-use)
