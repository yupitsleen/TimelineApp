# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

This is a React Native project bootstrapped with `@react-native-community/cli`. The main application code is in the `TimelineApp/` directory.

- `TimelineApp/App.tsx` - Main application component using the NewAppScreen template
- `TimelineApp/index.js` - App registration entry point
- `TimelineApp/__tests__/` - Jest test files
- `TimelineApp/android/` - Android native code and configuration
- `TimelineApp/ios/` - iOS native code and configuration

## Common Commands

**Development:**
```bash
cd TimelineApp
npm start          # Start Metro bundler
npm run android    # Build and run on Android
npm run ios        # Build and run on iOS
```

**Testing and Quality:**
```bash
cd TimelineApp
npm test          # Run Jest tests
npm run lint      # Run ESLint
```

**iOS Setup (first time or after native dependency changes):**
```bash
cd TimelineApp
bundle install                  # Install Ruby dependencies
bundle exec pod install        # Install CocoaPods dependencies
```

## Architecture

This is a standard React Native app using:
- **React Native 0.80.2** with React 19.1.0
- **TypeScript** for type safety
- **Jest** for testing with `react-test-renderer`
- **ESLint** with React Native configuration for linting
- **Metro** as the bundler
- **CocoaPods** for iOS dependency management

The app currently uses the default React Native new app screen template (`@react-native/new-app-screen`).

## Development Notes

- All commands should be run from the `TimelineApp/` directory
- iOS development requires Xcode and CocoaPods setup
- Android development requires Android Studio and Android SDK setup
- The app supports both light and dark mode via `useColorScheme`
- Node.js >= 18 is required