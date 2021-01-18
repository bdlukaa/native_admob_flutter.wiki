## Create and load a `RewardedAd`
You can load the ad when creating a new `RewardedAd`
```dart
RewardedAd rewardedAd = RewardedAd()..load();
```

Great! Now the ad is pre-loaded :)

## Show and reload the ad
You can show the ad, and as soon as the ad finish, you can load it again to use it again later
```dart
FlatButton(
  child: Text('+50 coins'),
  onPressed: () async {
    await rewardedAd.show();
    rewardedAd = RewardedAd()..load();
  },
)
```