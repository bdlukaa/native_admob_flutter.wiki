# Initialize

Before creating any ads, you must initalize the admob. It can be initialized only once:

```dart
import 'package:flutter/foundation.dart';

String get nativeUnitId {
  /// Always test with test ads
  if (kDebugMode)
    return NativeAds.nativeAdTestUnitId;
  else return 'your-native-ad-unit-id';
}

String get bannerUnitId {
  /// Always test with test ads
  if (kDebugmode)
    return NativeAds.bannerAdTestUnitId;
  else return 'you-banner-ad-unit-id';
}

void main() {
  // Add this line if you will initialize it before runApp
  WidgetsFlutterBinding.ensureInitialized();
  NativeAds.initialize(
    nativeAdUnitId: nativeAdUnitId,
    bannerAdUnitId: bannerAdUnitId,
  );
  runApp(MyApp());
}
```

❗NOTE:❗ Unit IDs `are NOT` App IDs

## Always test with test ads

When building and testing your apps, make sure you use test ads rather than live, production ads. Failure to do so can lead to suspension of your account.

Test Ids:
 - App ID: `ca-app-pub-3940256099942544~3347511713`
 - Native Unit ID: `ca-app-pub-3940256099942544/2247696110`
 - Banner Unit ID: `ca-app-pub-3940256099942544/6300978111`

They've been specially configured to return test ads for every request, and you're free to use it in your own apps while coding, testing, and debugging. Just make sure you replace it with your own ad unit ID before publishing your app.

For more information about how the Mobile Ads SDK's test ads work, see [Test Ads](https://developers.google.com/admob/android/test-ads).

## When to request native ads
Applications displaying native ads are free to request them in advance of when they'll actually be displayed. In many cases, this is the recommended practice. An app displaying a list of items with native ads mixed in, for example, can load native ads for the whole list, knowing that some will be shown only after the user scrolls the view and some may not be displayed at all.

***
| [Next: Creating an ad](Creating-an-ad) |
| -------------------------------------- |