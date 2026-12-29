<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS">
</p>

<h1 align="center">📱 Flutter learning apps</h1>

<p align="center">
  Small apps I built while working through a Flutter &amp; Dart course in 2023 and 2024.<br>
  Each folder is a complete Flutter project that runs on its own.
</p>

---

## 🗂️ What's inside

| App | Folder | What it shows |
| --- | --- | --- |
| 🎲 **Dice roller** | [`learningApp/flutter_application_test`](learningApp/flutter_application_test) | Stateful widgets, a gradient background and image assets. Tap to roll a random die. |
| ❓ **Quiz app** | [`learningApp/quiz_app/quiz_app_advanced_basics`](learningApp/quiz_app/quiz_app_advanced_basics) | Switching screens, passing data between widgets, Google Fonts, and a results summary of right and wrong answers. |
| ❓ **Quiz app (Section 4 rebuild)** | [`learningApp/Section_4/01 Starting Setup`](learningApp/Section_4/01%20Starting%20Setup) | The quiz app rebuilt with a cleaner folder layout (`data/`, `models/`, `questions_summary/`). |
| 💸 **Expense tracker** | [`learningApp/expense_tracker`](learningApp/expense_tracker) | Add expenses in a bottom sheet, swipe to delete with undo, and a per-category chart (food, travel, leisure, work). Uses `uuid` and `intl`. |

## 🧱 Repo layout

```text
.
└── learningApp/
    ├── flutter_application_test/      # dice roller
    ├── quiz_app/
    │   └── quiz_app_advanced_basics/  # quiz app
    ├── Section_4/
    │   └── 01 Starting Setup/         # quiz app, rebuilt
    └── expense_tracker/               # expense tracker
```

## 🚀 Running an app

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3, Flutter 3.10 or newer) and an emulator, a phone, or Chrome.

```bash
git clone https://github.com/TurboGhost777/Flutter.git
cd Flutter/learningApp/expense_tracker   # or any app folder above
flutter pub get
flutter run                              # add -d chrome to run it in the browser
```

Every app also has the standard Flutter test folder:

```bash
flutter test
```

## 🧹 Housekeeping

Build output (`build/`, `.dart_tool/`, `.gradle/`, IDE folders and `local.properties`) is ignored by the root [`.gitignore`](.gitignore), so only source code is tracked. Run `flutter pub get` once in an app folder to recreate what it needs.

## 📝 Credits

These apps follow along with a Flutter &amp; Dart course. The ideas and structure come from the course, and the code was typed out and tweaked by me while learning.
