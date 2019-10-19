This wiki documents the progress in building the handheld demo

Connectivity
Algorithm
Interface
Performance

1. Build a handheld device that can send IMU data over bluetooth to a host computer
2. Build a simple swift program to connect to a bluetooth device and print hello world
3. Work out a simple UX element and build it
4. Write the algorithm for the handheld
5. Connect the handheld to the iOS app

### Step1:
This tutorial gives a quick overview on using the nano 33 IMU
https://maker.pro/arduino/tutorial/how-to-use-the-arduino-nano-33-bles-built-in-imu

This tutorial explains using a serial monitor app on a smartphone to control a remote led connected to the Arduino
https://www.learnrobotics.org/blog/bluetooth-low-energy-ble-tutorial-for-arduino/

# iOS app development
I followed the "hello world" lessons : https://www.appcoda.com/learnswift/build-your-first-app.html

Issue: 'UISceneSession' is only available in iOS 13.0 or newer
Fix: https://sarunw.com/tips/create-new-ios12-project-in-xcode11/

Issue: Keychain access issue
Fix: https://stackoverflow.com/questions/46774005/codesign-wants-to-access-key-access-in-your-keychain-i-put-in-my-login-passwo

