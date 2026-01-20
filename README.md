This is a new [**React Native**](https://reactnative.dev) project, bootstrapped using [`@react-native-community/cli`](https://github.com/react-native-community/cli).

# Getting Started

> **Note**: Make sure you have completed the [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment) guide before proceeding.

## Step 1: Start Metro

First, you will need to run **Metro**, the JavaScript build tool for React Native.

To start the Metro dev server, run the following command from the root of your React Native project:

```sh
# Using npm
npm start

# OR using Yarn
yarn start
```

## Step 2: Build and run your app

With Metro running, open a new terminal window/pane from the root of your React Native project, and use one of the following commands to build and run your Android or iOS app:

### Android

```sh
# Using npm
npm run android

# OR using Yarn
yarn android
```

### iOS

For iOS, remember to install CocoaPods dependencies (this only needs to be run on first clone or after updating native deps).

The first time you create a new project, run the Ruby bundler to install CocoaPods itself:

```sh
bundle install
```

Then, and every time you update your native dependencies, run:

```sh
bundle exec pod install
```

For more information, please visit [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html).

```sh
# Using npm
npm run ios

# OR using Yarn
yarn ios
```

If everything is set up correctly, you should see your new app running in the Android Emulator, iOS Simulator, or your connected device.

This is one way to run your app — you can also build it directly from Android Studio or Xcode.

## Step 3: Modify your app

Now that you have successfully run the app, let's make changes!

Open `App.tsx` in your text editor of choice and make some changes. When you save, your app will automatically update and reflect these changes — this is powered by [Fast Refresh](https://reactnative.dev/docs/fast-refresh).

When you want to forcefully reload, for example to reset the state of your app, you can perform a full reload:

- **Android**: Press the <kbd>R</kbd> key twice or select **"Reload"** from the **Dev Menu**, accessed via <kbd>Ctrl</kbd> + <kbd>M</kbd> (Windows/Linux) or <kbd>Cmd ⌘</kbd> + <kbd>M</kbd> (macOS).
- **iOS**: Press <kbd>R</kbd> in iOS Simulator.

## Congratulations! :tada:

You've successfully run and modified your React Native App. :partying_face:

### Now what?

- If you want to add this new React Native code to an existing application, check out the [Integration guide](https://reactnative.dev/docs/integration-with-existing-apps).
- If you're curious to learn more about React Native, check out the [docs](https://reactnative.dev/docs/getting-started).

# ADB Commands for React Native Android Development

Android Debug Bridge (ADB) is essential for React Native Android development. Here are the most useful commands:

## Device Management

```sh
# List all connected devices
adb devices

# List devices with device names and states
adb devices -l

# Connect to a device via IP (requires USB connection first)
adb connect <device_ip>:<port>

# Disconnect from a wireless device
adb disconnect <device_ip>:<port>

# Restart ADB server
adb kill-server
adb start-server

# Get device serial number
adb get-serialno
```

## App Management

```sh
# Install an APK
adb install <path_to_apk>

# Install APK from split APKs
adb install-multiple <apk1> <apk2> ...

# Uninstall an app
adb uninstall <package_name>

# Clear app data
adb shell pm clear <package_name>

# List installed packages
adb shell pm list packages

# List system packages
adb shell pm list packages -s

# List third-party packages
adb shell pm packages -3

# Get app info (version code, version name, installer)
adb shell dumpsys package <package_name>

# Grant permission to an app
adb shell pm grant <package_name> <permission>

# Revoke permission from an app
adb shell pm revoke <package_name> <permission>
```

## Debugging and Logging

```sh
# View real-time device logs (logcat)
adb logcat

# Clear logs
adb logcat -c

# View logs with filters (example: React Native warnings)
adb logcat | grep ReactNativeJS

# View logs with specific tag
adb logcat *:S <tag>:V

# Save logs to file
adb logcat > logfile.txt

# View logs for specific package
adb logcat --pid=$(adb shell pidof <package_name>)

# View only errors and warnings
adb logcat *:S E:V W:V

# Monitor battery usage
adb shell dumpsys battery

# Check performance stats
adb shell dumpsys meminfo <package_name>
```

## File Management

```sh
# Push file to device
adb push <local_path> <device_path>

# Pull file from device
adb pull <device_path> <local_path>

# List files on device
adb shell ls <device_path>

# Remove file from device
adb shell rm <device_path>

# Create directory on device
adb shell mkdir <device_path>

# Change file permissions
adb shell chmod 755 <device_path>
```

## Shell and System Commands

```sh
# Execute shell command on device
adb shell <command>

# Start activity
adb shell am start -n <package_name>/<activity_name>

# Restart app
adb shell am force-stop <package_name>
adb shell am start -n <package_name>/<activity_name>

# View running processes
adb shell ps

# Check device info
adb shell getprop

# Get specific device property
adb shell getprop ro.build.version.release  # Android version

# Set device property
adb shell setprop <property_name> <value>

# Screenshot
adb shell screencap -p /sdcard/screenshot.png
adb pull /sdcard/screenshot.png

# Record screen
adb shell screenrecord /sdcard/recording.mp4

# Open Android settings
adb shell am start -a android.settings.SETTINGS
```

## React Native Specific Commands

```sh
# Start Metro bundler and build APK
npm run android

# Start Metro bundler only
npm start

# Build release APK
cd android && ./gradlew assembleRelease

# Build debug APK
cd android && ./gradlew assembleDebug

# Install debug APK to device
cd android && ./gradlew installDebug

# Open React Native developer menu (when app is running)
# Press Ctrl+M (Windows/Linux) or Cmd+M (macOS) on emulator/simulator

# Reload JS (in app)
# Press R twice or select "Reload" from developer menu

# Open React Native debugger
adb shell input keyevent 82  # Opens menu on device

# Clear Metro bundler cache
npm start -- --reset-cache

# Clear Android build cache
cd android && ./gradlew clean
```

## Performance and Diagnostics

```sh
# Monitor network traffic
adb shell tcpdump -i any -p -s 0 -w /sdcard/capture.pcap

# Check CPU usage
adb shell top

# Monitor frame rates (useful for performance)
adb shell dumpsys framestats <package_name>

# Check if app is using 64-bit architecture
adb shell getprop ro.product.cpu.abilist

# View ANR (Application Not Responding) and crash logs
adb logcat | grep -E "(ANR|FATAL|crash)"

# Get build fingerprint
adb shell getprop ro.build.fingerprint

# Check available storage
adb shell df /data
```

## Useful Tips

- **Multiple Devices**: Use `-s <device_serial>` flag with any adb command to target a specific device
  ```sh
  adb -s <device_serial> install app.apk
  ```

- **Forwarding Ports**: Forward device ports to local machine
  ```sh
  adb forward tcp:8081 tcp:8081  # For Metro bundler
  adb forward tcp:8081 tcp:8081
  ```

- **Wireless Debugging** (Android 11+):
  ```sh
  adb pair <device_ip>:<port> --code <pairing_code>
  adb connect <device_ip>:<port>
  ```

- **Reverse Port Forwarding**: Forward local ports to device
  ```sh
  adb reverse tcp:8081 tcp:8081
  ```

# Troubleshooting

If you're having issues getting the above steps to work, see the [Troubleshooting](https://reactnative.dev/docs/troubleshooting) page.

# Learn More

To learn more about React Native, take a look at the following resources:

- [React Native Website](https://reactnative.dev) - learn more about React Native.
- [Getting Started](https://reactnative.dev/docs/environment-setup) - an **overview** of React Native and how setup your environment.
- [Learn the Basics](https://reactnative.dev/docs/getting-started) - a **guided tour** of the React Native **basics**.
- [Blog](https://reactnative.dev/blog) - read the latest official React Native **Blog** posts.
- [`@facebook/react-native`](https://github.com/facebook/react-native) - the Open Source; GitHub **repository** for React Native.
