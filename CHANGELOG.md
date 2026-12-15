## 3.0.5

- Fixed Android source-set configuration with Android Gradle Plugin 9.3.

## 3.0.4

- Fixed iOS compilation for asynchronous data-source and playback-speed callbacks.

## 3.0.0
- Breaking: Raised the minimum supported iOS version to 15.0.
- Fixed AVAudioSession activation and deactivation on the main thread.

## 2.2.0
- Breaking: iOS support is now Swift Package Manager only. CocoaPods support
  and the Objective-C iOS implementation have been removed. Consumers must use
  a Flutter version with SwiftPM plugin support.
- Migrated Android plugin builds to Flutter's built-in Kotlin support.
- Updated minimum Flutter SDK to 3.44 and Dart SDK to 3.12.0.
- Converted the iOS plugin implementation to an all-Swift package under
  `ios/threadable_better_player`.

## 1.0.0
Initial release.
