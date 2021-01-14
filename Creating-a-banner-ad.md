# Creating an ad
To create an ad, use the widget `BannerAd`:
```dart
BannerAd(size: BannerSize.BANNER)
```

The default size is `SMART_BANNER`

## Smart Banners
Smart Banners are ad units that render screen-width banner ads on any screen size across different devices in either orientation. Smart Banners detect the width of the device in its current orientation and create the ad view that size.\
Three ad heights are implemented in smart banners:
| Ad height | Screen height |
| --------- | ------------- |
| 32 dp     | ≤ 400 dp      |
| 50 dp     | > 400 dp and ≤ 720 dp |
| 90 dp     | > 720 dp      |

### Usage
```dart
BannerAd(
  ...
  size: BannerSize.SMART_BANNER,
  ...
)
```

## Other sizes
| Name             | `Width`x`Height` | Availability       |
| ---------------- | ---------------- | ------------------ |
| BANNER           | 320x50           | Phones and Tablets |
| LARGE_BANNER     | 320x100          | Phones and Tablets |
| MEDIUM_RECTANGLE | 320x250          | Phones and Tablets |
| FULL_BANNER      | 468x60           | Tablets            |
| LEADERBOARD      | 728x90           | Tablets            |

### Usage
```dart
BannerAd(
  ...
  size: BannerSize.`Name` /* (`BANNER`, `FULL_BANNER`, etc) */,
  ...
)
```

## Custom size
To define a custom banner size, set your desired `BannerSize`, as shown here:
```dart
BannerAd(
  ...
                     // width, height
  size: BannerSize.fromWH(300, 50),
  size: BannerSize(Size(300, 50)),
  ...
)
```