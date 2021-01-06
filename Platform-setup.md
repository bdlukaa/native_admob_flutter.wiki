- [x] Android
- [ ] iOS

Google only supports native ads on mobile. Web and desktop are out of reach

## Android

Add your ADMOB App ID ([How to find it?](https://support.google.com/admob/answer/7356431)) in `AndroidManifest.xml`.

```xml
<manifest>
  <application>
    <!-- Sample AdMob app ID: ca-app-pub-3940256099942544~3347511713 -->
    <meta-data
      android:name="com.google.android.gms.ads.APPLICATION_ID"
      android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy">
  </application>
</manifest>
```

Change `minSdkVersion` to `19`. It's the minimum sdk version required by flutter to use a PlatformView. [Learn more](https://flutter.dev/docs/development/platform-integration/platform-views#on-the-platform-side)

```groovy
android {
    defaultConfig {
        minSdkVersion 19
    }
}
```

### Enabling hybrid composition

Once initialized, you can enable hybrid composition as following:

```dart
NativeAds.useHybridComposition = true;
```

Or you can enable it on initialization:

```dart
NativeAds.initialize(useHybridComposition: true);
```

It's enabled by default on Android 19. Note that on Android versions prior to Android 10 Hybrid Composition has some [performance drawbacks](https://flutter.dev/docs/development/platform-integration/platform-views?tab=android-platform-views-kotlin-tab#performance).

#### **Note**: It autommatically does the checking for you about the android version, so you don't need to worry about it.

## iOS

iOS is currently not supported (I don't have an Apple environment :/).
Feel free to [create a pull request](https://github.com/bdlukaa/native_admob_flutter/pulls) with the implementation for it :)

***
| [Next: Initialize](Initialize) |
| ------------------------------ |
