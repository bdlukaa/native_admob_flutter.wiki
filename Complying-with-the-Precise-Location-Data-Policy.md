Recent updates to the [Google Publisher Policies](https://support.google.com/adsense/answer/9335564#use_of_device_and_location_data) have introduced new notice and consent requirements for publishers who pass users’ precise location data to Google, for ads-related purposes.

If this policy applies to you, the snippet below shows one way you could inform your users of this data sharing:

```dart
void presentConsentOverlay(BuildContext context) {
  showDialog(
    context: context,
    builder: (context) => AlertDialog(
      title: Text('Location data'),
      content: Text(
        'We may use your location and share it with third parties, ' +
        'for the purposes of personalized advertising, analytics and ' +
        'attribution. To learn more, visit our privacy policy at ' +
        'https://myapp.com/privacy.',
      ),
    ),
    actions: [
      FlatButton(
        child: Text('OK'),
        // TODO: Log user consent
        onPressed: () => Navigator.pop(context),
      ),
    ],
  );
}

// To use the above method:
presentConsentOverlay(context);
```