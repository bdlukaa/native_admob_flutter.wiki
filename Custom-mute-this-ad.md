The "Mute This Ad" feature provides users with the ability to close or to stop seeing ads and signal which ads aren't interesting to them. Here's what the default, non-custom version looks like:
![](https://developers.google.com/admob/images/mute-this-ad.png)

With native_admob_flutter, you have the option to implement your own UI to enable a user to mute the native ad. Here's how it's done.

# Request custom Mute This Ad
The first step is to enable the custom Mute This Ad feature using requestCustomMuteThisAd on the NativeAdOptions class on the NativeAd constructor:

```dart
NativeAd(
  ...,
  options: NativeAdOptions(
    requestCustomMuteThisAd: true,
  ),
```