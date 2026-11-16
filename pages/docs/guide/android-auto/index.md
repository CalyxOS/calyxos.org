---
title: Android Auto
description: Android Auto on CalyxOS
redirect_from: /android-auto/
---

CalyxOS 6.4.2 and newer versions include Android Auto support, To use it, you need to enable it first and install a few apps that it depends on. Note that it only works on your main profile, and not on a work profile or private space.

### Initial Android Auto setup
#### 1. Enable Android Auto
Go to Settings -> Connected devices -> Connection preferences and tap "Enable/disable Android Auto" the toggle it on.

#### 2. Installed required apps
Android Auto checks for the following apps and won't work properly without them:
- [Google Maps](https://play.google.com/store/apps/details?id=com.google.android.apps.maps)
- [Google](https://play.google.com/store/apps/details?id=com.google.android.googlequicksearchbox)
- [Speech Recognition & Synthesis](https://play.google.com/store/apps/details?id=com.google.android.tts)

You have two options for installing these apps:
- Official apps: Download them from the Aurora Store, which lets you install official Google apps without signing in to a Google account, these are the links above.
- Stubs: A stub is a minimal placeholder app that uses the same package name as the real app but has little to no actual functionality. It's only job is to meet Android Auto's checks that the app is installed. Some folks prefer stubs because they don't want to install Google apps on their phones or to save storage space. Note that the CalyxOS team doesn't provide these stubs and that while Android Auto will start, some of its functionality might not work as expected if you use stubs instead of official apps. One community-maintained set is available at [rik-shaw/aa-stubs](https://github.com/rik-shaw/aa-stubs).

Regardless of where you choose to install these apps from, you can always restrict their network access with Datura Firewall.

#### 3. Update Android Auto
After installing the required apps, update the Android Auto app from the Aurora Store.

#### 4. Connect to your car
Connect your phone to your car for Android Auto with a high quality cable and follow the on screen setup. 

To use Android Auto wirelesly, follow the steps below. Wireless Android Auto might be unreliable on CalyxOS; a wired connection is the most dependable option.

### Enabling Wireless Android Auto 
1. Go to Settings -> Connected devices -> Connection preferences -> Android Auto.
2. Scroll to the bottom and tap on the "Versions and Permission Info". The row will expand to show teh installed apps that support Android Auto
3. Tap the Version section 10 times. A popup will ask you if you want to enable developer settings. Tap "OK".
4. Tap the three dot menu in the top right corner and select Developer settings.
5. Turn on the Wireless Android Auto toggle.

### Apps installed outside the Play Store

Android Auto does not show apps installed outside the Play Store by default. CalyxOS already spoofs the installation source on apps installed using the Aurora Store as if they were installed by the Play Store app (microG Companion here), however this doesn't cover apps installed from F-Droid or other sources.

Luckily, Android Auto offers a hidden developer option to allow unknown sources. To enable it:

1. Open Android Auto's Developer settings (steps 1-4 under "Enabling Wireless Android Auto" above).
2. Turn on "Unknown sources".

### Security and privacy

Android Auto is a proprietary system app that requires multiple privileged permissions to work (e.g. to allow routing system audio to the car) with these permissions granted by default. We include Android Auto in CalyxOS, but only as a signed stub, and completely disabled and hidden by default, until you enable it.

There are things that you can do to make it more private, such as using the stubs, firewalling it and the apps, but it still may not be satisfactory depending on your threat model.

Android Auto is not the only way to use your phone for navigation in a car, and you could consider simple phone car stands instead, and simply use the navigation in CoMaps and other apps.

#### Firewalling Android Auto

Using the Firewall app to block Android Auto's access to the network breaks wireless Auto, therefore it is only possible to use Android Auto firewalled if you're connecting to the car with a cable.

Feel free to contact us at [[community]] for any questions or concerns.
