# Quick Setup Guide for CineLog

## 🚀 Quick Start (3 Steps)

### 1. Install Dependencies
Open terminal in the project folder and run:
```bash
flutter pub get
```

### 2. Run the App
```bash
flutter run
```
Select your target device when prompted (web, windows, android, etc.)

### 3. Login with Test Credentials

Use any of these DummyJSON test users:

| Username | Password |
|----------|----------|
| `emilys` | `emilyspass` |
| `michaelw` | `michaelwpass` |
| `sophiab` | `sophiabpass` |
| `jamesd` | `jamesdpass` |
| `oliviaw` | `oliviawpass` |

**Important**: The API expects a `username`, not an email!

## 📱 What to Expect

### App Flow:
1. **Splash Screen** (2 seconds) - Shows CineLog logo
2. **Onboarding** (3 pages) - Swipe through movie tracking features
3. **Login Screen** - Enter username and password
4. **Home Screen** - Browse trending movies, search, and view profile
5. **Movie Details** - Tap any movie to rate, review, and log it

## ✅ Assignment Requirements - All Met!

### Required Features:
- ✅ **DummyJSON API Integration**: `https://dummyjson.com/auth/login`
- ✅ **Dio Package**: Used for all HTTP requests
- ✅ **Login Existing User**: Works with all DummyJSON test accounts
- ✅ **Success Handling**: 
  - Stores access token and refresh token
  - Fetches user data from `/auth/me`
  - Navigates to home screen
  - Shows success message
- ✅ **Failure Handling**:
  - Displays error in SnackBar
  - Shows red borders on form fields
  - Displays validation messages
  - Handles network errors gracefully

## 🎨 App Design

### Design Features:
- **Name**: **CineLog**
- **Theme**: Orange (`#FF6B35`) with cinema dark theme
- **Purpose**: **Movie Logging App** (Letterboxd-style)

### New Features:
1. **Movie Browsing**: Grid of trending films
2. **Movie Details**: Full-screen poster, ratings, genres
3. **Star Rating System**: Interactive 5-star rating
4. **Review Writing**: Text field for movie reviews
5. **Movie Logging**: Save watched films with date
6. **Profile Stats**: Track total films, yearly count, reviews
7. **Search**: Find movies by genre
8. **Bottom Navigation**: Films, Search, Profile tabs

### UI/UX Updates:
- Movie poster cards with rounded corners
- Cinema-themed dark background (`#14181C`)
- Elevated cards (`#2C3440`)
- Orange accent color for CTAs and ratings
- Responsive grid layout
- Smooth navigation transitions

## 🔍 Testing the Login

### Test Success Case:
1. Enter username: `emilys`
2. Enter password: `emilyspass`
3. Click "Login"
4. ✅ See loading spinner
5. ✅ Navigate to home screen
6. ✅ See "Welcome back, emilys!" message

### Test Failure Case:
1. Enter username: `wronguser`
2. Enter password: `wrongpass`
3. Click "Login"
4. ❌ See error message in SnackBar
5. ❌ Form fields show red border
6. ❌ Stay on login screen

### Test Validation:
1. Leave username empty
2. Click "Login"
3. ❌ See "Required" validation message

## 📱 App Structure

```
CineLog App
│
├── Splash Screen
│   └── Shows logo and app name
│
├── Onboarding (3 pages)
│   ├── Track Every Film You Watch
│   ├── Rate and Review
│   └── Discover New Films
│
├── Login Screen
│   ├── Email/Username input
│   ├── Password input
│   ├── Login button (with loading state)
│   ├── Social login buttons (UI only)
│   └── Sign up link (UI only)
│
└── Home Screen (after login)
    ├── Films Tab
    │   ├── Welcome message
    │   ├── Trending movies grid
    │   └── Movie cards (tap to view details)
    │
    ├── Search Tab
    │   ├── Search input
    │   └── Genre chips
    │
    └── Profile Tab
        ├── User avatar
        ├── Statistics cards
        └── Recent activity (watched movies)

Movie Detail Screen
├── Full poster image
├── Title, year, genre
├── Average rating
├── 5-star rating input
├── Review text field
└── "Log This Film" button
```

## 🎯 Key Code Sections

### Authentication Logic (`lib/main.dart`):

```dart
// Line ~309-367: Login submission
Future<void> _submit() async {
  // Validates form
  // Shows loading state
  // Calls DummyJSON API
  // Handles success/failure
  // Navigates on success
}
```

### API Configuration:
```dart
final Dio _dio = Dio(
  BaseOptions(baseUrl: 'https://dummyjson.com'),
);
```

### Success Navigation:
```dart
Navigator.pushReplacement(
  context,
  MaterialPageRoute(builder: (_) => HomePage(username: username)),
);
```

## 🛠️ Troubleshooting

### Issue: "Flutter not found"
**Solution**: Install Flutter SDK and add to PATH
```bash
# Check Flutter installation
flutter doctor
```

### Issue: "Dio package error"
**Solution**: Run dependencies install
```bash
flutter pub get
```

### Issue: Login fails with valid credentials
**Solution**: Check internet connection - app needs to reach `dummyjson.com`

### Issue: "Target of URI doesn't exist" errors
**Solution**: These errors appear before running `flutter pub get`. They're expected and will disappear after installing dependencies.

## 📊 Movie Data

Currently uses **placeholder data** with Pexels images. Movies include:
- The Shawshank Redemption (1994)
- The Godfather (1972)
- The Dark Knight (2008)
- Pulp Fiction (1994)
- Forrest Gump (1994)
- Inception (2010)

**For Production**: Integrate with [TMDB API](https://www.themoviedb.org/settings/api) for real movie data.

## ✨ Try These Features

After logging in:

1. **Browse Movies**: Scroll through trending films
2. **View Details**: Tap any movie card
3. **Rate a Film**: Tap stars to give 1-5 rating
4. **Write Review**: Share your thoughts in text field
5. **Log Movie**: Click "Log This Film" button
6. **View Profile**: Check your stats and watched films
7. **Search**: Explore by genre

## 🎬 That's It!

You now have a fully functional movie logging app with:
- ✅ Working authentication (DummyJSON + Dio)
- ✅ Success/failure handling
- ✅ Beautiful Letterboxd-inspired UI
- ✅ Movie rating and logging features

**Enjoy tracking your films!** 🍿

