# Basic Steps

1. Install libtool, automake, cmake, carthage, and cocoapods: `brew install
   libtool automake cmake carthage cocoapods`
2. Run carthage bootstrap in the project root directory: `carthage update ` then `carthage bootstrap
   --platform iOS` (this may take some time)
3. Run pod install in the project root directory: `pod install`
4. Open `.xcworkspace` file in Xcode.
5. Build & Run.

# Run on real devices

If you want to run Pass for iOS on your real devices, here are a few more steps.

1. Xcode project configuration
    - Select the `pass` target. First, under the "General" tab, change the Bundle Identifier to something like `com.yourdomain.passforios` ("com.yourdomain" is just an example), check "Automatically manage signing", and select your Team. Then, under the "Capabilities" tab, check your group under "App Groups", uncheck the original one. 
    - Select the `passExtension` target. First, under the "General" tab, change the Bundle Identifier to `com.yourdomain.passforios.extension`, check "Automatically manage signing", and select your Team. Then, under the "Capabilities" tab, check your group under "App Groups", uncheck the original one.
    - Select the `passKit` target. First, under the "General" tab, change the Bundle Identifier to `com.yourdomain.passforios.passKit`.

2. Modify the codes
    - Modify `passKit/Helpers/Globals.swift`, change the `bundleIdentifier` variable to `com.yourdomain.passforios`.