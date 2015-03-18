Use the following procedure to set up a new tablet with buendia.

1. Tablet welcome (turn on for the first time)

 a. Language: UK English, Region: United Kingdom; then let the tablet reboot

 b. Language: UK English (again)

 c. Welcome: Check "I am aware of the important information" and continue

 d. Wi-Fi connection: skip
 
 e. Join the world of Sony: skip

 f. Accounts: skip

 g. Location services: Uncheck "Enable location services" and continue

 h. Tap "Finish"

 i. Data disclaimer: Tap "Next" just once

 j. Data disclaimer: Uncheck "Help improve quality" then tap "Done"

2. Home screen cleanup

 a. Remove all items on the primary home screen except for the clock and camera app

 b. Delete all four other home screens (long-press an empty space in a home screen, then press the 'X' button in the top right corner)

3. Get APKs

 a. Go to Wi-Fi (pull down from top-right corner long-press the Wi-Fi button, then click Wi-Fi in the pop-up menu)

 b. Turn Wi-Fi on and connect to GoogleGuest

 c. Open Chrome, when asked to sign in, say No thanks

 d. Go to http://jenkins.projectbuendia.org:1337/

 e. Download the latest client-master APK.

 f. Go to http://jenkins.projectbuendia.org:1337/pilot

 g. Download the google-keyboard APK.

 h. Pull down from top-right corner, tap Wi-fi icon to turn Wi-fi off.
4. Install APKs

 a. Open Settings, go to Personal > Security, turn on Device Administration > Unknown sources

 b. Pull down notification list from top-left corner, select the google keyboard apk, Install, Open.  Follow the wizard: Step 1, enable Google Keyboard.  Step 2, select Google Keyboard as default input method.  Step 3, tap Finished.

 c. Open Settings again, go to Personal > Language & input.  Disable all keyboards other than Google Keyboard.

 d. Pull down notification list from top-left corner, select the buendia client apk, Install, do not open the app.

 e. Open app list (square of 9 white dots in top-right corner), grab the "Buendia" app and add it to the home screen.

5. Disable notifications

 a. Open Settings, go to Personalisation > Manage notifications.

 b. Switch to the All tab, turn off notifications for these annoying apps:

  i. Xperia Lounge

  ii. Google Play Store

  iii. Update Centre

  iv. One-Touch Setup

6. Turn on 'tap to wake up'

 a. Open Settings, go to Display.

 b. Click 'Tap to wake up'

7. Configure wifi

 a. Open Settings, go to wifi, connect to the same network as the Buendia server.

8. Initial sync (should only be performed for development tablets)

 a. Open the app

 b. If necessary, go to Settings and change the server URL, username, and password, then close settings

 c. Wait for Guest User to appear and tap the Guest User square.  After some loading ("Syncing observations...", etc.) the main list of tents should appear.  This step is optional; it just makes for a snappier first user experience and also helps you confirm that you have the correct username and password.

 d. If this process has been performed on a production tablet, clear the data before shipping by following the instructions in the section below.

***

**WARNING WARNING**: A tablet that has been used with one server **MUST BE CLEARED** before it can be safely used with any different server.  (Damage to the server data is unlikely but it may create an inconsistent state on the tablet.)

To clear the app:
1. Open Settings, then Apps. Scroll down and select "Buendia".

2. Tap "Clear data".

3. Go back to the home screen and start the Buendia app.

4. Tap "Guest User" and wait for first sync ("Syncing patients...", etc.)

Clearing the app is harmless and simply causes it to download a new copy of everything from the server.  No data is truly lost when you clear the app.
