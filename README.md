# Contact List UI — Flutter Live Test

A basic Flutter contact-list screen created as a module live-test exercise.

## Current Implementation
- Contact cards rendered with Flutter `ListView.builder`
- Sample names and phone numbers
- Text fields for name and phone input
- Add button shown in the interface

## Known Limitations
The current `lib/main.dart` uses a fixed sample contact list. The Add button has an empty callback, and the text fields are not connected to application state. The repository therefore represents a static UI exercise rather than a complete contact manager.

## Technology
- Flutter
- Dart
- Material UI

## Run
```bash
git clone https://github.com/nurul-00/liveTest_13.git
cd liveTest_13
flutter pub get
flutter run
```

## Quality Checks
```bash
flutter analyze
flutter test
```

## Status
Educational UI assignment. No license is currently specified.
