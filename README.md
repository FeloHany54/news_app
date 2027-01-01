# Bitcoin News App

A Flutter mobile app for browsing Bitcoin-related news from [NewsAPI](https://newsapi.org/). The app displays matching headlines and article images in a dark-themed interface, and lets users open an article's details.

## Features

- Fetches article data from the NewsAPI `everything` endpoint.
- Displays article images, publication dates, and headlines in a scrollable feed.
- Opens a dedicated article details screen.
- Includes a fallback image when an article has no image.

## Tech stack

- Flutter and Dart
- `http` for API requests
- NewsAPI for article data

## Getting started

### Requirements

- Flutter SDK compatible with Dart 3.8 or later
- A NewsAPI account and API key

### Run locally

```bash
git clone https://github.com/FeloHany54/news_app.git
cd news_app
flutter pub get
flutter run
```

The app currently requests articles for the fixed search term `bitcoin`. API availability and results depend on the NewsAPI account and plan.

> **Before production use:** The API key is currently embedded in the Flutter client. Client-side keys can be extracted from an app bundle; use a backend to protect the key, or another approach appropriate for your deployment, before shipping this app.

## Project structure

```text
lib/
├── app_api.dart                  # NewsAPI request
├── main.dart                     # App entry point
├── model/
│   └── news_response.dart        # API response models
├── screens/
│   ├── details_screen.dart       # Article details
│   └── home_screen.dart          # News feed
└── widgets/
    ├── image_item_witget.dart    # Network article image
    └── news_item_widget.dart     # Article preview
```
