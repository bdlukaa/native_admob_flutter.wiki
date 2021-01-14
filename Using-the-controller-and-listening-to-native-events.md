## Initialize 

```dart
final controller = NativeAdController();

// Dispose the controller. 
// You can't use the it again once it's disposed
@override
void dispose() {
  controller.dispose();
  super.dispose();
}
```

## Listen to events

```dart
@override
void initState() {
  super.initState();
  controller.onEvent.listen((e) {
      final event = e.keys.first;
      switch (event) {
        case NativeAdEvent.loading:
          print('loading');
          break;
        case NativeAdEvent.loaded:
          print('loaded');
          break;
        case NativeAdEvent.loadFailed:
          final errorCode = e.values.first;
          print('loadFailed $errorCode');
          break;
        case NativeAdEvent.impression:
          print('ad rendered');
          break;
        case NativeAdEvent.clicked;
          print('clicked');
          break;
        case NativeAdEvent.muted:
          showDialog(
            ...,
            builder: (_) => AlertDialog(title: Text('Ad muted')),
          );
          break;
        default:
          break;
      }
  });
}
```

## Listen to video events

```dart
@override
void initState() {
  super.initState();
  controller.onVideoEvent.listen((e) {
    final event = e.keys.first;
    switch (event) {
      case AdVideoEvent.start:
        print('video started');
        break;
      case NativeAdEvent.play:
        print('video played');
        break;
      case AdVideoEvent.pause:
        print('video paused');
        break;
      case AdVideoEvent.end:
        print('video finished');
        break;
      case AdVideoEvent.mute;
        print('video muted');
        break;
      default:
        break;
    }
  });
}
```

***
| [Next: Ad Options](Native-Ad-Options) |
| ------------------------------------- |