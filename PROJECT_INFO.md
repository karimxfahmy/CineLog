# CineLog - Movie Logging Application

## 📱 About

CineLog is a beautiful Flutter application for tracking and rating movies you've watched. Inspired by Letterboxd, it provides an elegant interface for movie enthusiasts to log their viewing history, rate films, and write reviews.

## ✨ Features

- **User Authentication**: Secure login with DummyJSON API
- **Movie Discovery**: Browse trending films with beautiful poster layouts
- **Rating System**: Interactive 5-star rating for each film
- **Movie Logging**: Track what you've watched with dates
- **Reviews**: Write and save your thoughts about films
- **User Profile**: View your statistics and watch history
- **Search**: Find films by genre
- **Dark Theme**: Cinema-inspired dark mode design

## 🎨 Design

- **Primary Color**: Orange (#FF6B35) - Warm and inviting
- **Background**: Dark (#14181C) - Cinema-style dark theme
- **Cards**: Elevated (#2C3440) - Modern card design
- **Typography**: Roboto font family
- **Icons**: Material Design

## 🚀 Quick Start

### Prerequisites
- Flutter SDK 3.5.3 or higher
- Dart SDK
- Internet connection (for authentication)

### Installation

```bash
# Install dependencies
flutter pub get

# Run the app
flutter run
```

### Test Login

Use these DummyJSON test credentials:
- **Username**: `emilys`
- **Password**: `emilyspass`

Other test users: `michaelw`, `sophiab`, `jamesd`, `oliviaw`

## 📱 Screens

1. **Splash Screen** - App branding with movie icon
2. **Onboarding** - 3 pages introducing features
3. **Login** - Authentication with validation
4. **Home** - 3 tabs (Films, Search, Profile)
5. **Movie Detail** - Rate, review, and log films

## 🔐 Authentication

The app uses DummyJSON authentication API:
- **Login**: `POST https://dummyjson.com/auth/login`
- **User Data**: `GET https://dummyjson.com/auth/me`

Features:
- ✅ Form validation
- ✅ Loading states
- ✅ Success handling (token storage + navigation)
- ✅ Error handling (messages + visual feedback)

## 🎬 Sample Movies

The app includes 6 sample movies:
1. The Shawshank Redemption (1994) - 4.5⭐
2. The Godfather (1972) - 4.8⭐
3. The Dark Knight (2008) - 4.7⭐
4. Pulp Fiction (1994) - 4.6⭐
5. Forrest Gump (1994) - 4.4⭐
6. Inception (2010) - 4.6⭐

## 🛠️ Technology Stack

- **Framework**: Flutter 3.5.3
- **Language**: Dart
- **HTTP Client**: Dio 5.7.0
- **API**: DummyJSON
- **State Management**: StatefulWidget
- **Design**: Material Design 3

## 📦 Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  dio: ^5.7.0
```

## 🎯 App Flow

```
Splash (2s)
    ↓
Onboarding (3 pages)
    ↓
Login
    ↓
Home (Films/Search/Profile)
    ↓
Movie Detail
    ↓
Rate & Log
```

## 📱 Platform Support

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 🔧 Configuration

### Android
- Package: `com.example.cinelog`
- Min SDK: As per Flutter config
- App Name: CineLog

### iOS
- Bundle ID: `com.example.cinelog`
- Display Name: CineLog
- Supports: Portrait, Landscape

### Web
- Name: CineLog
- Theme: #FF6B35
- Background: #14181C

## 📝 Notes

- Movie data is currently placeholder (Pexels images)
- User sessions are not persisted (in-memory only)
- Movie logs are stored locally in state
- For production: integrate TMDB API for real movie data

## 🚀 Future Enhancements

- [ ] Persistent storage (SQLite/Hive)
- [ ] Real movie API integration (TMDB)
- [ ] Social features (follow users, see reviews)
- [ ] Watchlist management
- [ ] Advanced search and filters
- [ ] Statistics and insights
- [ ] Share to social media
- [ ] Offline mode

## 📄 License

Copyright © 2025 com.example. All rights reserved.

## 🎬 Credits

- Design inspired by Letterboxd
- Movie images from Pexels
- Authentication via DummyJSON API

---

**CineLog** - Your personal film diary 🎬🍿


