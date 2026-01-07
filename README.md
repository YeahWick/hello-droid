# hello-droid

A Hello World Android app built with Apache Cordova.

## Prerequisites

Before building the app, you need to install:

1. **Node.js and npm** - Already included
2. **Cordova CLI** - Install globally:
   ```bash
   npm install -g cordova
   ```

3. **Android Development Tools**:
   - [Java JDK 17](https://adoptium.net/) or higher
   - [Android Studio](https://developer.android.com/studio) or Android SDK Command-line Tools
   - Set environment variables:
     ```bash
     export ANDROID_HOME=$HOME/Android/Sdk
     export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
     export PATH=$PATH:$ANDROID_HOME/platform-tools
     ```

## Project Setup

Install dependencies:
```bash
npm install
```

## Build Commands

### Build for Android
```bash
cordova build android
```

This creates a debug APK at:
```
platforms/android/app/build/outputs/apk/debug/app-debug.apk
```

### Build for production
```bash
cordova build android --release
```

### Run on device/emulator
```bash
cordova run android
```

### Run with live reload
```bash
cordova run android --livereload
```

## Project Structure

```
hello-droid/
├── config.xml          # Cordova app configuration
├── package.json        # Node.js dependencies
├── www/                # Web app source code
│   ├── index.html      # Main HTML file
│   ├── css/            # Stylesheets
│   ├── js/             # JavaScript files
│   └── img/            # Images
└── platforms/          # Generated platform-specific code
```

## App Details

- **Package ID**: com.hellodroid.app
- **App Name**: HelloDroid
- **Target SDK**: Android 35

## Troubleshooting

If you get "ANDROID_HOME not found" error:
- Make sure Android SDK is installed
- Set ANDROID_HOME environment variable
- Verify with: `echo $ANDROID_HOME`

If build fails with Gradle errors:
- Check Java version: `java -version` (need JDK 17+)
- Clear Gradle cache: `cd platforms/android && ./gradlew clean`
