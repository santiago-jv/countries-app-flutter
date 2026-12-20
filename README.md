# Countries app

Flutter app for browsing countries and viewing a selected country's details. The REST Countries client is in `lib/services/get_contries.dart`. The country model lives in `lib/models/country.dart`.

## Run locally

Use a Flutter SDK that bundles Dart 2.15.1 or later in the 2.x line. The current SDK constraint excludes Dart 3.

```sh
flutter pub get
flutter devices
flutter run
```

Select a device, load the country list and open a detail view. If the list is empty, check the REST Countries response against the fields expected by the country model before changing the widgets in `lib/layout/`.
