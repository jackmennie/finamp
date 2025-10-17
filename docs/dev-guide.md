# Finamp Developer Guide
This guide will help you set up your development environment and get started with contributing to Finamp, an open-source Jellyfin music player.

## Prerequisites

### MacOS
1. Install Flutter
    ```
    # Install Homebrew if you don't have it
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

    # Install Flutter
    brew install --cask flutter

    # Verify installation
    flutter --version
    ```
2. Install Xcode
    - Download and install Xcode from the Mac App Store
    - Open Xcode and accept the license agreement
    - Install Xcode command line tools:
        `xcode-select --install`
    - Configure Xcode for Flutter:
        ```
        sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
        sudo xcodebuild -license accept
        ```
3. Install Android Studio
    - Download from https://developer.android.com/studio
    - Install the Android SDK and platform tools
    - Configure Android emulator
4. Install Rust (required by Finamp's dependencies)
    ```
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    source $HOME/.cargo/env
    ```
5. Install CocoaPods (for iOS Development)
    ```
    brew install cocoapods 
    echo 'export PATH="$PATH:/opt/homebrew/bin"' >> ~/.zshrc    
    source ~/.zshrc 
    ```
### Windows
TBA

## Setting up

1. Clone the repository
2. Install dependencies with `flutter pub get`

## Running the App
### iOS
1. `open -a Simulator`
2. `flutter run`

### Android
TBA

### MacOS
TBA

### Windows
TBA

## Command Cheatsheet
```
# Run app in debug mode
flutter run

# Run app in release mode
flutter run --release

# Run on a specific device
flutter run -d <device_id>

# List connected devices
flutter devices

# Check environment and dependencies
flutter doctor

# Clean build files
flutter clean

# Get packages
flutter pub get

# Update packages
flutter pub upgrade

# Generate localization files
flutter gen-l10n

# Analyze code
flutter analyze

# Run tests
flutter test
```

### Package Management
```
# Add a dependency
flutter pub add <package_name>

# Add a dev dependency
flutter pub add --dev <package_name>

# Remove a dependency
# (Remove from pubspec.yaml, then run flutter pub get)
```