# CineLog - Movie Logging App

A beautiful Flutter application for tracking and rating movies you've watched, inspired by Letterboxd.

## 🎬 Features

- **User Authentication**: Login using DummyJSON API with Dio package
- **Movie Discovery**: Browse trending films with beautiful card layouts
- **Movie Details**: View detailed information about each film
- **Rating System**: Rate movies with a 5-star system
- **Movie Logging**: Log films you've watched with reviews
- **User Profile**: Track your watched films and viewing statistics
- **Search**: Search for films by title or genre
- **Modern UI**: Dark theme with Letterboxd-inspired design

## 🔐 Authentication

The app uses the DummyJSON authentication API: `https://dummyjson.com/auth/login`

### Test Credentials

You can use any of the test users from DummyJSON. For example:
- **Username**: `emilys`
- **Password**: `emilyspass`

Other test users: `michaelw`, `sophiab`, `jamesd`, etc.
Check [DummyJSON Users](https://dummyjson.com/users) for more test accounts.

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (3.5.3 or higher)
- Dart SDK
- An IDE (VS Code, Android Studio, or IntelliJ)

### Installation

1. **Clone or navigate to the project**
   ```bash
   cd path/to/cinelog
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

   Or for specific platforms:
   ```bash
   flutter run -d chrome        # Web
   flutter run -d windows       # Windows
   flutter run -d android       # Android
   flutter run -d ios           # iOS
   ```

## 📱 App Structure

### Screens

1. **Splash Screen** - App loading with CineLog branding
2. **Onboarding** - Three screens introducing the app features
3. **Login Screen** - Authentication with DummyJSON API
4. **Home Screen** (3 tabs)
   - **Films**: Browse trending movies
   - **Search**: Find films by genre or title
   - **Profile**: View your watched films and stats
5. **Movie Detail Screen** - Rate, review, and log films

### Key Features Implemented

#### Authentication (Assignment Requirement)
- ✅ Login with DummyJSON API using Dio package
- ✅ Success handling - navigates to home screen
- ✅ Failure handling - displays error messages
- ✅ Loading states during authentication
- ✅ Form validation

#### Movie Logging Features
- **Browse Movies**: Grid layout with movie posters
- **Rate Movies**: Interactive 5-star rating system
- **Write Reviews**: Share your thoughts about films
- **Log Films**: Track what you've watched
- **View History**: See your watched movies in profile

## 🎨 Design

The app uses a Letterboxd-inspired design with:
- **Dark Theme**: `#14181C` background (classic cinema dark)
- **Primary Color**: `#FF6B35` (warm orange accent)
- **Card Color**: `#2C3440` (elevated surfaces)
- **Typography**: Roboto font family
- **Icons**: Material Design icons

## 📦 Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  dio: ^5.7.0  # HTTP client for API calls
```

## 🔧 Technical Implementation

### Authentication Flow

1. User enters username and password
2. App sends POST request to `https://dummyjson.com/auth/login`
3. On success:
   - Receives access token and refresh token
   - Fetches user data using `/auth/me` endpoint
   - Navigates to home screen
4. On failure:
   - Displays error message in SnackBar
   - Shows red border on input fields

### State Management

- Uses `StatefulWidget` for local state management
- Controllers for text inputs
- Loading states for async operations

### API Integration

```dart
final Dio _dio = Dio(
  BaseOptions(baseUrl: 'https://dummyjson.com'),
);

// Login request
final response = await _dio.post(
  '/auth/login',
  data: {
    'username': username,
    'password': password,
    'expiresInMins': 30,
  },
);
```

## 📸 Screenshots

The app includes:
- Beautiful movie poster grids
- Smooth animations
- Responsive design
- Dark theme throughout

## 🎯 Assignment Requirements

✅ **All requirements met:**

1. ✅ Use DummyJSON authentication API (`https://dummyjson.com/docs/auth#auth-login`)
2. ✅ Use Dio package for HTTP requests
3. ✅ Login existing user functionality
4. ✅ Handle Success result (navigate to home, show success message)
5. ✅ Handle Failure result (show error, display validation)

## 🔄 Future Enhancements

- Connect to real movie API (TMDB)
- Persistent storage with SQLite
- Social features (follow users, see their reviews)
- Lists and watchlists
- Advanced filtering and sorting
- Offline mode
- Share reviews on social media

## 🐛 Troubleshooting

### "Flutter not recognized"
Make sure Flutter is installed and added to your PATH:
```bash
flutter doctor
```

### "Dio package not found"
Run:
```bash
flutter pub get
```

### Login issues
Make sure you're using valid DummyJSON test credentials. The API expects:
- `username` field (not email)
- Valid test user from DummyJSON

## 📝 Notes

- The app currently uses placeholder movie data (images from Pexels)
- For production, integrate with [TMDB API](https://www.themoviedb.org/settings/api)
- User sessions are not persisted (add SharedPreferences for persistence)
- Movie logs are stored in memory only (add local database for persistence)

## 👨‍💻 Development

Built with Flutter and Dart, following Material Design principles with a custom dark theme optimized for movie browsing.

---

**CineLog** - Your personal film diary 🎬
