# ✈️ Travel App

> A Flutter practice app for discovering places to visit, with data loaded from a REST API.

## ✨ Features

* 👋 **Welcome screens:** a swipeable introduction to the app.
* 🗺️ **Discover:** browse places loaded from the API.
* 📄 **Place details:** photo, price, location, rating and description, with a group size selector.
* 🔍 **Search:** look up places by name.
* 👤 **Profile:** a simple profile screen.

The booking and edit profile buttons are design only for now.

## 🛠️ Tech Stack

* Flutter and Dart
* Cubit (`flutter_bloc`) for app navigation and state
* Provider for search
* `http` for the REST API
* `flutter_screenutil` for responsive sizes

## 📁 Project Structure

```
lib/
├── cubit/       # app states and navigation logic
├── model/       # place model
├── pages/       # welcome, home, details, search, profile
├── services/    # API calls
├── util/        # colors and text
├── widgets/     # reusable widgets
└── main.dart
```

## 🚀 Getting Started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3).

```bash
git clone https://github.com/dinaSaleh2001/Travel_App.git
cd Travel_App
flutter pub get
flutter run
```

The places come from a public practice API, so the app needs that server to be online.

## 👩‍💻 Developer

**Dina Saleh**

* GitHub: [dinaSaleh2001](https://github.com/dinaSaleh2001)
* LinkedIn: [Dina Saleh](https://www.linkedin.com/in/dina-saleh-a815b8249/)
