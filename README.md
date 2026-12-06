# Contact List UI — Flutter Live Test

<p align="center"><strong>A static contact-list interface built as a Flutter module live-test exercise.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Current UI](#current-ui)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Run the Application](#run-the-application)
- [Current Limitations](#current-limitations)
- [Suggested Next Steps](#suggested-next-steps)
- [License](#license)

## Overview
This repository contains a basic Flutter contact-list screen created for a module live-test exercise. It demonstrates the visual structure of a list-based interface, sample contact cards, and text fields for contact information.

The current source is a **static UI exercise**, not a complete contact manager. The Add button currently has an empty callback, and the text fields are not connected to application state.

## Current UI
The visible implementation includes:
- Contact cards rendered with `ListView.builder`.
- A fixed sample list of names and phone numbers.
- A text field for a contact name.
- A text field for a phone number.
- An Add button displayed in the interface.

The sample contacts are defined in `lib/main.dart`. The displayed values are demonstration data rather than a persistent address book.

## Technology Stack
- Flutter
- Dart
- Material UI widgets
- `ListView.builder` for rendering repeated contact rows

## Project Structure
```text
liveTest_13/
├── lib/
│   └── main.dart       # Main screen and sample contact data
├── pubspec.yaml        # Flutter package configuration
└── README.md
```

## Prerequisites
Install:
- Flutter SDK
- Dart SDK (included with Flutter)
- Android Studio or VS Code with Flutter and Dart extensions
- Android emulator or supported device

Verify your environment:
```bash
flutter doctor
```

## Getting Started
Clone the repository:
```bash
git clone https://github.com/nurul-00/liveTest_13.git
cd liveTest_13
```

Install dependencies:
```bash
flutter pub get
```

## Run the Application
```bash
flutter run
```

To choose a specific connected target:
```bash
flutter devices
flutter run -d <device-id>
```

## Current Limitations
- The contact list is a fixed sample list.
- The Add button has an empty callback.
- The text fields are not connected to application state.
- There is no edit or delete workflow.
- Contact data is not persisted.
- There is no search, sorting, or device-contact integration.

These limitations are documented intentionally so the repository is not mistaken for a completed contact-management application.

## Suggested Next Steps
A practical development sequence:
1. Create a `Contact` model with name and phone fields.
2. Add text controllers and input validation.
3. Connect the Add button to state management.
4. Display newly added contacts in the list.
5. Add edit and delete actions.
6. Add persistence if contacts should survive app restarts.
7. Write widget tests for form submission and list updates.
8. Add an empty state and accessible labels.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
