## Handling errors
Errors can be handled by any ads by listening to their events

### Interstitial, Rewarded and App Open Ads

```dart
ad.onEvent.listen((e) {
  final event = e.keys.first;
  switch (event) {
    case InterstitialAdEvent.loadFailed:
      final error = e.values.first;
      print('load failed: ${error.code}');
      break;
    case InterstitialAdEvent.showFailed:
      final error = e.values.first;
      print('show failed: ${error.code}');
      break;
    default:
      break;
  }
});
```

Instead of `InterstitialAdEvent`, you can use:
  - `RewardedAdEvent` for Rewarded Ads
  - `AppOpenEvent` for App Open Ads

### Native and Banner Ads

You must attach a controller to the ad widget.

```dart
final controller = NativeAdController(); /* or BannerAdController(), if you're using banner ad */

Widget build(BuildContext context) {
  return NativeAd(controller: controller); /* or BannerAd() */
}

ad.onEvent.listen((e) {
  final event = e.keys.first;
  switch (event) {
    case NativeAdEvent.loadFailed: /* or BannerAdEvent */
      final error = e.values.first;
      print('load failed: ${error.code}');
      break;
    default:
      break;
  }
});
```

### [Common error codes](https://support.google.com/admob/thread/3494603?hl=en)
0. Internal error
> Something happened internally; for instance, an invalid response was received from the ad server
1. Invalid request
> The ad request was invalid; for instance, the ad unit ID was incorrect
2. Network error
> The ad request was unsuccessful due to network connectivity
3. No fill
> The ad request was successful, but no ad was returned due to lack of ad inventory

### From open ads
1. Reused ad
> You're reusing an ad. This will rarely happen because this error is handled by the plugin
2. Ad not ready
> The ad is not ready to be shown
3. App not in foreground
> The app must be in foreground so the ad can be shown

You can see the list for iOS error codes [here](https://developers.google.com/admob/ios/api/reference/Enums/GADErrorCode)