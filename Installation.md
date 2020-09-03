<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>


## Packages
* Flutter
* TensorFlow Lite
* Microsoft Image Composite Editor

## Installation
### Windows
1.  Install [Android Studio](https://developer.android.com/studio)
  * Follow the installation wizard from android studio website
  * **Note the installation directory of the Anroid SDK**
  * Deafult location is `C:\Users\<username>\AppData\Local\Android\sdk`

2. Install Flutter
  * Download the following installation bundle to get the [latest stable release of the Flutter SDK (1.17.1)](https://storage.googleapis.com/flutter_infra/releases/stable/windows/flutter_windows_1.17.1-stable.zip)

  * For other release channels, and older builds, see the SDK archive page.

  * Extract the zip file and place the contained flutter in the desired installation location for the Flutter SDK (for example, `C:\src\flutter` do not install Flutter in a directory like `C:\Program Files\` that requires elevated privileges).

  * You are now ready to run Flutter commands in the Flutter Console!

### Adding Flutter to PATH
If you wish to run Flutter commands in the regular Windows console, take these steps to add Flutter to the PATH environment variable:

From the Start search bar, enter ‘env’ and select Edit environment variables for your account.

Make an entry called `ANDROID_HOME` with the directory path of your android sdk.

Under User variables check if there is an entry called Path:

If the entry exists, append the full path to `flutter\bin` using ; as a separator from existing values. Your window should look like the iamge in figure 1.
<p align="center">
<img src="https://i.imgur.com/bkHoC32.png") />
</p>
<p align="center"><b>Figure 1.</b> Environment variables for your user</p>

If the entry doesn’t exist, create a new user variable named Path with the full path to `flutter\bin` as its value.


Lastly add these variables to your Path variables:
  * `%ANDROID_HOME%\tools`

  * `%ANDROID_HOME%\platform-tools`

  * `%ANDROID_HOME%\emulator`

These additions should resemble the image in figure 2.

<p align="center">
<img src="https://i.imgur.com/y58t4RN.png" />
</p>
<p align="center"><b>Figure 2.</b> Path variable list</p>

Note that you have to close and reopen any existing console windows for these changes to take effect. All of these instructions were taken from the Flutter documentation, so if you encounter any issues please review those first before opening an issue.

### Running the Project

1. Run `flutter pub get` in your terminal
2. Run `flutter run` in order to launch the gradle debug process. 
> Please note that you must either have an Android device plugged in with USB debugging enabled or have an emulator running.
3. If you are running the project after several modifications, it is recommended that you run `flutter clean` prior to steps 1 and 2.