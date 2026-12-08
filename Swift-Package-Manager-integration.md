# Swift Package Manager Integration

The Mobile Messaging Flutter plugin supports Swift Package Manager (SPM) on iOS starting with version **10.0.0**. Choose the instructions for the plugin version in your app's `pubspec.yaml`:

| Plugin version | iOS integration | Swift module for `MobileMessagingPluginApplicationDelegate` when using SPM |
|---|---|---|
| [10.x](#swift-package-manager-on-plugin-10x) | SPM or CocoaPods | `infobip_mobilemessaging` |
| [11.x](#migrating-from-cocoapods-to-spm) | **SPM only** | `MobileMessaging` |

> ### Notice
> CocoaPods integration is **DEPRECATED** and is not available in plugin 11.0.0 or later. If you're upgrading from 10.x to 11.x, follow the [11.x setup and migration steps](#migrating-from-cocoapods-to-spm). Apps staying on 10.x can [switch to SPM without upgrading the plugin major version](#swift-package-manager-on-plugin-10x).

---

## Background

The plugin ships a `Package.swift` manifest under `ios/infobip_mobilemessaging/`. Flutter wires it into `ios/Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage`, and Xcode fetches `MobileMessaging` and its dependencies from [mobile-messaging-sdk-ios](https://github.com/infobip/mobile-messaging-sdk-ios).

- Use Flutter **3.44.0 or newer** for this integration. Flutter 3.44 defaults to Swift Package Manager for iOS unless it was explicitly disabled. The `flutter config` setting applies to the local Flutter installation.
- If a `Podfile` exists in your app's `ios/` folder, Flutter keeps using CocoaPods for the dependencies listed in it, alongside the Swift packages. It must not contain any `MobileMessaging` pods.

---

## Prerequisites

For the **11.x** setup below:

- **Flutter 3.44.0 or higher**, with Swift Package Manager support enabled
- **Xcode 16 or higher**
- **iOS deployment target 15.0 or higher**
- A Swift `AppDelegate.swift` (an Objective-C `AppDelegate.m` is not supported)

---

## Migrating from CocoaPods to SPM

These steps cover **plugin 11.x**, for both new integrations and upgrades from 10.x. If you're starting with a new app that has no CocoaPods artifacts, skip step 3.

### 1. Enable Swift Package Manager support in Flutter

```bash
flutter config --enable-swift-package-manager
```

This is a global Flutter tooling setting (stored in your Flutter config), not a per-project setting.

### 2. Update the plugin

In your `pubspec.yaml`, update the plugin to version **11.0.0 or above**:

```yaml
dependencies:
  infobip_mobilemessaging: ^11.0.0
```

### 3. Remove the CocoaPods artifacts

If your app no longer needs CocoaPods for any dependency, remove its CocoaPods artifacts. Keep `Runner.xcworkspace` and its Runner project reference:

```bash
cd ios
pod deintegrate
rm -f Podfile Podfile.lock
rm -rf Pods
cd ..
```

If other dependencies of your app still require CocoaPods, keep the `Podfile` for them, but remove any `MobileMessaging` pods from it and run `pod install`.

### 4. Ensure your deployment target is 15.0+

Set the minimum deployment target in Xcode's **Runner** target build settings (`IPHONEOS_DEPLOYMENT_TARGET`) to `15.0` or higher.

### 5. Generate Flutter’s Swift package integration

```bash
flutter pub get
flutter build ios --config-only
```

Flutter generates `ios/Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage` from the plugin manifests. Xcode resolves the package dependencies when you build. Do not edit the generated package.

### 6. Update the Runner's AppDelegate

Open `ios/Runner.xcworkspace` in Xcode. The `MobileMessaging` module is provided through the plugin's Swift package, so you don't need to add the SDK package or link it to the **Runner** target yourself. If you use a notification service extension, link the `MobileMessagingNotificationExtension` product to the extension target.

Use a Swift `AppDelegate.swift`. Register Flutter plugins when the implicit engine is ready, then install the SDK's notification delegate:

```swift
import Flutter
import UIKit
import MobileMessaging

@main
@objc class AppDelegate: FlutterAppDelegate, FlutterImplicitEngineDelegate {
  func didInitializeImplicitFlutterEngine(_ engineBridge: FlutterImplicitEngineBridge) {
    GeneratedPluginRegistrant.register(with: engineBridge.pluginRegistry)
    MobileMessagingPluginApplicationDelegate.install()
  }
}
```

If your app already implements this callback, add the installer after registration rather than registering plugins twice. For an app using the iOS scene lifecycle, keep your scene delegate based on `FlutterSceneDelegate`. An Objective-C `AppDelegate.m` is not supported by this plugin integration. Build from Xcode or run `flutter run -d <device-id>` from the Flutter project.

---

## Swift Package Manager on plugin 10.x

Use these steps if you want SwiftPM **without upgrading to 11.x**. Plugin 10.x ships both a Swift package manifest and a podspec. With SwiftPM enabled, use the Swift package for Mobile Messaging. Other dependencies can still use CocoaPods.

**Prerequisites:** Xcode 16 or newer, an iOS deployment target of 15.0 or higher, and a Swift `AppDelegate.swift` for the SPM integration. Flutter introduced the SwiftPM flag in 3.24, but that alone does not guarantee compatibility with the plugin's Swift package. Use Flutter 3.44 or newer for the steps below.

1. Keep the plugin on **10.x** in `pubspec.yaml`, for example:

   ```yaml
   dependencies:
     infobip_mobilemessaging: ^10.0.0
   ```

2. Enable SPM and generate the iOS project configuration from the Flutter app directory:

   ```bash
   flutter config --enable-swift-package-manager
   flutter pub get
   flutter build ios --config-only
   ```

3. Keep `ios/Runner.xcworkspace` and open it in Xcode. If switching this app from CocoaPods, remove any explicit Mobile Messaging pod entries so the SDK isn't linked twice. [Removing all CocoaPods artifacts](#3-remove-the-cocoapods-artifacts) is optional and applies only if no other app dependencies need them.
4. In `ios/Runner/AppDelegate.swift`, use `import infobip_mobilemessaging` for the 10.x SwiftPM delegate. Unlike 11.x, **the plugin itself** provides the delegate, so you don't need to link `MobileMessaging` directly just to call `install()`.

   For an app that still registers Flutter plugins in `didFinishLaunchingWithOptions`:

   ```swift
   import Flutter
   import UIKit
   import infobip_mobilemessaging

   @main
   @objc class AppDelegate: FlutterAppDelegate {
     override func application(
       _ application: UIApplication,
       didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
     ) -> Bool {
       MobileMessagingPluginApplicationDelegate.install()
       GeneratedPluginRegistrant.register(with: self)
       return super.application(application, didFinishLaunchingWithOptions: launchOptions)
     }
   }
   ```

   If your app already uses `FlutterImplicitEngineDelegate`, keep registering plugins in `didInitializeImplicitFlutterEngine` and call `install()` after registration, as in the [11.x snippet](#6-update-the-runners-appdelegate), but keep the **10.x** `import infobip_mobilemessaging`. Do not register plugins twice.
5. Build from Xcode or run `flutter run -d <device-id>` from the Flutter project.

---

### Rich notifications
To integrate the Notification Service Extension for Rich Notifications and better delivery reporting on iOS, follow the guide [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-Swift-Package-Manager#notification-service-extension).

### WebRTCUI is opt-in

The SPM integration does **not** download or link WebRTCUI by default. To enable it, set the `INFOBIP_WEBRTCUI_ENABLED` environment variable to `1` (or `true`) in the environment that resolves the package, before running `flutter pub get` / `flutter build ios`:

```bash
export INFOBIP_WEBRTCUI_ENABLED=1
flutter build ios
```

Since this is read at package-manifest resolution time (not app runtime), it must be exported in the shell/CI environment — Xcode scheme "Environment Variables" don't apply. If you resolve packages by opening `Runner.xcworkspace`/`.xcodeproj` directly in Xcode's GUI, export the variable and launch Xcode from that same shell (`open -a Xcode .`), or run `launchctl setenv INFOBIP_WEBRTCUI_ENABLED 1` and relaunch Xcode.

If you toggle the flag after the package has already been resolved, clear the cached resolution first (`flutter clean`, delete `ios/.build`/`Package.resolved`, or use Xcode's **File > Packages > Reset Package Caches**).

## Staying on CocoaPods

> ### Notice
> Staying on CocoaPods is **DEPRECATED** and only possible with plugin versions below 11.0.0, which will not receive iOS updates after the CocoaPods Trunk becomes read-only. Plugin 11.0.0 and newer can't be integrated via CocoaPods.

To keep using a plugin version below 11.0.0 with CocoaPods, disable the SPM flag and keep the existing `ios/Podfile` in your project:
```bash
# disable the SPM flag
flutter config --no-enable-swift-package-manager

# fetch the dependencies
flutter pub get

# build the iOS project
flutter build ios
```

---

## Troubleshooting

### SPM package resolution fails

Ensure you have a stable internet connection the first time Xcode resolves packages (either via `flutter build ios` or opening the project directly), since it needs to fetch packages from GitHub.

### Module 'infobip_mobilemessaging' not found

On **10.x** with SPM, this is the correct module for the delegate. Check that SwiftPM is enabled, run `flutter pub get` and `flutter build ios --config-only`, and reopen `ios/Runner.xcworkspace`. If you upgraded to **11.x**, change the delegate import to `MobileMessaging` instead.

### Module 'MobileMessaging' not found

On **11.x**, check that Swift Package Manager is enabled and that Flutter generated its package integration (`flutter pub get`, then `flutter build ios --config-only`). If Swift Package Manager was disabled, enable it:

```bash
flutter config --enable-swift-package-manager
```

After enabling it, run the `flutter build ios` command again.

### Deployment target error

If you are seeing the error: `FlutterGeneratedPluginSwiftPackage has a lower minimum deployment target`, ensure that the `IPHONEOS_DEPLOYMENT_TARGET` flag on the **Runner** target (and on the `MobileMessagingNotificationServiceExtension` target, if present) is set to `15.0` or higher.

If you do not want to modify the flag manually, simply run the command:
```bash
flutter build ios --config-only
```

### Still seeing CocoaPods being used after enabling the flag

Follow [step 3 of the migration guide above](#3-remove-the-cocoapods-artifacts). Other Flutter plugins may still use CocoaPods; that does not mean this plugin does. Keep `Runner.xcworkspace` and reopen it after the migration.
