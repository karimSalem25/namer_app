# Copilot Instructions for AI Agents

## Project Overview
- This is a Flutter application project (`namer_app`).
- The main entry point is `lib/main.dart`, which contains a standard Flutter counter app scaffold.
- The project is structured for cross-platform support: Android, iOS, web, Windows, macOS, and Linux.

## Key Files & Directories
- `lib/main.dart`: Main app logic and UI entry point.
- `pubspec.yaml`: Project metadata, dependencies, and Flutter configuration.
- `test/`: Contains widget and unit tests (e.g., `widget_test.dart`).
- Platform folders (`android/`, `ios/`, `web/`, `windows/`, `macos/`, `linux/`): Platform-specific build and config files.

## Developer Workflows
- **Build & Run:**
  - Use `flutter run` to launch the app on the default device.
  - Use `flutter build <platform>` to build for a specific platform (e.g., `flutter build apk`, `flutter build ios`).
- **Testing:**
  - Run all tests with `flutter test`.
- **Hot Reload:**
  - Use hot reload in supported IDEs or press `r` in the terminal during `flutter run`.

## Project Conventions
- Uses the default Flutter project structure and patterns.
- Follows linting rules defined in `analysis_options.yaml` and enforced by `flutter_lints`.
- UI is built using Flutter's widget tree pattern (see `lib/main.dart`).
- No custom assets or fonts are configured by default; add them in `pubspec.yaml` under `assets:` or `fonts:` as needed.

## Integration & Dependencies
- Relies on the official Flutter SDK and `cupertino_icons` for iOS-style icons.
- No custom backend or API integration is present by default.
- To add dependencies, update `pubspec.yaml` and run `flutter pub get`.

## Examples
- To add a new screen, create a Dart file in `lib/`, define a `StatelessWidget` or `StatefulWidget`, and update the navigation in `main.dart`.
- To add a package, add it to `dependencies:` in `pubspec.yaml` and run `flutter pub get`.

## References
- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)

---

*Update this file if you introduce new architectural patterns, workflows, or conventions specific to this project.*
