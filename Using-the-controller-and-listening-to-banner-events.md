## Using controller and listening to events

```dart
// Init the controller
final controller = BannerAdController();

@override
void initState() {
  super.initState();
  controller.onEvent.listen((e) {
      final event = e.keys.first;
      switch (event) {
        case BannerAdEvent.loading:
          print('loading');
          break;
        case BannerAdEvent.loaded:
          print('loaded');
          break;
        case BannerAdEvent.loadFailed:
          final errorCode = e.values.first;
          print('loadFailed $errorCode');
          break;
        case BannerAdEvent.impression:
          print('ad rendered');
          break;
        case BannerAdEvent.clicked;
          print('clicked');
          break;
        default:
          break;
      }
  });
}

// Use the controller in the BannerAd
@override
Widget build(BuildContext context) {
  return BannerAd(controller: controller);
}

// Dispose the controller. 
// You can't use the it again once it's disposed
@override
void dispose() {
  controller.dispose();
  super.dispose();
}
```