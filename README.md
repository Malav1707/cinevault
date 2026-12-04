# CineVault 🎬

A modern Flutter movie & TV series discovery app built with Clean Architecture, BLoC state management, Hive local storage, and the TMDB API.

## Features

- **Movies Discovery:** Browse now playing, popular, and top-rated movies with a featured hero carousel
- **TV Shows Discovery:** Explore on-air, popular, and top-rated TV series
- **Rich Media Details:** View ratings, genres, runtime, story overview, cast, reviews, trailers, season episodes, and similar titles
- **Instant Multi-Search:** Search across both movies and TV shows
- **Offline Watchlist:** Bookmark movies and series locally with Hive persistence and instant feedback
- **Dark Cinema UI:** Midnight slate theme (`#0F1117`), coral-amber accents (`#FF6B35`), and DM Sans typography

## Screenshots

<p align="center">
  <img src="screenshots/01.png" width="240" alt="Movies Home" />
  <img src="screenshots/02.png" width="240" alt="Popular & Top Rated" />
  <img src="screenshots/03.png" width="240" alt="Movie Details" />
  <img src="screenshots/04.png" width="240" alt="Cast & Reviews" />
  <img src="screenshots/05.png" width="240" alt="TV Shows" />
  <img src="screenshots/06.png" width="240" alt="Season Episodes" />
  <img src="screenshots/07.png" width="240" alt="Search" />
  <img src="screenshots/08.png" width="240" alt="Watchlist" />
</p>

## Tech Stack & Architecture

- **Architecture:** Feature-first Clean Architecture (`data`, `domain`, `presentation`)
- **State Management:** `flutter_bloc`
- **Navigation:** `go_router` with `ShellRoute` bottom navigation
- **Dependency Injection:** `get_it`
- **Networking:** `dio` + TMDB REST API
- **Local Persistence:** `hive` & `hive_flutter`

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Malav1707/cinevault.git
cd cinevault
```

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and add your [TMDB API key](https://www.themoviedb.org/settings/api):

```env
API_KEY=your_api_key_here
API_BASE_URL=https://api.themoviedb.org/3
```

### 4. Run the app

```bash
flutter run
```

## Packages

- [cached_network_image](https://pub.dev/packages/cached_network_image)
- [carousel_slider](https://pub.dev/packages/carousel_slider)
- [cupertino_icons](https://pub.dev/packages/cupertino_icons)
- [dartz](https://pub.dev/packages/dartz)
- [dio](https://pub.dev/packages/dio)
- [equatable](https://pub.dev/packages/equatable)
- [flutter_bloc](https://pub.dev/packages/flutter_bloc)
- [flutter_dotenv](https://pub.dev/packages/flutter_dotenv)
- [flutter_rating_bar](https://pub.dev/packages/flutter_rating_bar)
- [get_it](https://pub.dev/packages/get_it)
- [go_router](https://pub.dev/packages/go_router)
- [google_fonts](https://pub.dev/packages/google_fonts)
- [hive](https://pub.dev/packages/hive)
- [hive_flutter](https://pub.dev/packages/hive_flutter)
- [path_provider](https://pub.dev/packages/path_provider)
- [readmore](https://pub.dev/packages/readmore)
- [shimmer](https://pub.dev/packages/shimmer)
- [stream_transform](https://pub.dev/packages/stream_transform)
- [url_launcher](https://pub.dev/packages/url_launcher)

## Acknowledgements

- Originally adapted from [mohamadayash22/flutter-movie-app](https://github.com/mohamadayash22/flutter-movie-app), inspired by [Build a Movie App - FlutterFlow](https://www.youtube.com/watch?v=ZPkVRoa1AA8) by [@abuanwar072](https://github.com/abuanwar072/).
- Movie and TV metadata powered by [TMDB](https://www.themoviedb.org/).

## Author

- **Malav** — [@Malav1707](https://github.com/Malav1707)
