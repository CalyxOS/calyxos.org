---
title: Android Auto
description: Android Auto on CalyxOS
redirect_from: /android-auto/
---

CalyxOS 6.4.2 and newer versions include Android Auto support. It has to be enabled from **Settings** → **Connected devices** → **Connection preferences** → **Enable/disable Android Auto** first. Note that it only works on your main profile, and not on a work profile or private space.

## Getting it to work

After enabling Android Auto support, you'll need to update Android Auto using Aurora Store.
To work properly Android Auto also requires some additional apps, which can be installed from Aurora Store:

- [Google Maps](https://play.google.com/store/apps/details?id=com.google.android.apps.maps)
- [Google](https://play.google.com/store/apps/details?id=com.google.android.googlequicksearchbox)
- [Speech Recognition & Synthesis](https://play.google.com/store/apps/details?id=com.google.android.tts)

You can firewall these apps.

If you do not wish to install these apps, you can use [stubs](https://github.com/rik-shaw/aa-stubs) instead. 

After that, you can connect it to your car, and follow the steps indicated on screen.

## Apps installed outside the Play Store

Android Auto does not show apps installed outside the Play Store by default. CalyxOS already spoofs the installation source on apps installed using the Aurora Store as if they were installed by the Play Store app (microG Companion here), however this doesn't cover apps installed from F-Droid or other sources.

Luckily, Android Auto offers a hidden developer option to allow unknown sources. To enable it:

1. Open Settings -> Connected devices -> Connection preferences -> Android Auto
1. Scroll down to the end of the page
1. Tap on "Version" until you've enabled developer options
1. Tap on the three dots on the top right corner, then developer options
1. Enable "Unknown sources"

## Security and privacy

Android Auto is proprietary and requires multiple privileged permissions to work (such as to allow it to route the system audio to the car), it is a system app and has a lot of permissions granted by default. We include it in CalyxOS, but only as a signed stub, and completely disabled and hidden by default, that is, until you enable it.

There are things that you can do to make it more private, such as using the stubs, firewalling it and the apps, but it still may not be satisfactory dependending on your threat model.

Android Auto is not the only way to use your phone for navigation in a car, and you could consider simple phone car stands instead, and simply use the navigation in CoMaps and other apps.

### Firewalling Android Auto

Using the Firewall app to block Android Auto's access to the network breaks wireless Auto, therefore it is only possible to use Android Auto firewalled if you're connecting to the car with a cable.

Feel free to contact us at [[community]] for any questions or concerns.
