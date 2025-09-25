# ALMA Flutter App

A Flutter clone of the Alumni Linking and Management Application (ALMA) website.

## Features

- **Role-based Authentication**: Login system with different user roles (Student, Alumni, Admin)
- **Dashboard Navigation**: Sidebar navigation with tabs for different sections
- **Alumni Directory**: Search and browse alumni members
- **Job Board**: View and apply for job opportunities
- **Messages**: Chat system for connecting with other users
- **News Feed**: Stay updated with latest news and announcements
- **Profile Management**: Manage personal profile information

## Design Features

- **Purple Gradient Theme**: Matching the original website's color scheme (#2D1B69)
- **Modern UI**: Glass-morphism effects and smooth animations
- **Responsive Design**: Optimized for different screen sizes
- **Material Design**: Following Flutter's Material Design principles

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK (2.19.0 or higher)

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd alma_flutter_app
```

2. Install dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

### Building for Production

To build an APK for Android:
```bash
flutter build apk
```

To build for iOS:
```bash
flutter build ios
```

## Project Structure

```
lib/
├── main.dart                    # App entry point
├── providers/
│   └── user_provider.dart       # User state management
├── screens/
│   ├── login_screen.dart        # Login screen
│   └── dashboard_screen.dart    # Main dashboard
├── screens/sections/
│   ├── alumni_directory_screen.dart
│   ├── jobs_screen.dart
│   ├── chat_screen.dart
│   ├── news_screen.dart
│   └── profile_screen.dart
└── widgets/
    ├── navbar.dart              # Top navigation bar
    └── sidebar.dart             # Side navigation menu
```

## Color Palette

- **Primary**: #2D1B69 (Deep purple)
- **Secondary**: #6B5B95 (Light purple)
- **Background**: #F8F9FE (Light grayish blue)
- **Text**: #2C2C54 (Dark gray)
- **Card Background**: #FFFFFF (White)

## Features Implemented

✅ Login screen with role-based authentication
✅ Dashboard with sidebar navigation
✅ Alumni directory with search functionality
✅ Job board with job listings
✅ Messages/chat interface
✅ News feed with articles
✅ Profile management screen
✅ Responsive design
✅ Smooth animations and transitions
✅ Material Design components

## Future Enhancements

- Real-time messaging system
- Push notifications
- Advanced search filters
- File upload functionality
- Integration with backend API
- Offline support
- Dark mode toggle

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.
