---
title: Android Auto
description: Android Auto on CalyxOS
redirect_from: /android-auto/
---

CalyxOS 6.4.2 and newer versions include Android Auto. It has to be enabled from **Settings** → **Connected devices** → **Connection preferences** → **Enable/disable Android Auto** first. Note that it only works on your main profile, and not on a work profile or private space.

## Getting it to work

After enabling Android Auto support, you'll need to update Android Auto using Aurora Store.
To work properly Android Auto also requires some additional apps:

- [Google Maps](https://play.google.com/store/apps/details?id=com.google.android.apps.maps)
- [Google](https://play.google.com/store/apps/details?id=com.google.android.googlequicksearchbox)
- [Speech Recognition & Synthesis](https://play.google.com/store/apps/details?id=com.google.android.tts)

They can also be installed through Aurora Store. If you do not wish to install these apps, you can use stubs instead: 
- [Google Maps](https://github.com/sn-00-x/aa4mg/blob/master/system/product/app/Maps/Maps.apk)
- [Google](https://github.com/dylangerdaly/Gcam-Services-Provider/releases) 
- [Speech Recognition & Synthesis](https://github.com/sn-00-x/aa4mg/blob/master/system/product/app/GoogleTTS/GoogleTTS.apk) 

After that, you can connect it to your car, and follow the steps indicated by the car and app.

## Apps installed outside the Play Store

Android Auto does not show apps installed outside the Play Store by default. CalyxOS already spoofs the installation source on apps installed using the Aurora Store as if they were installed by the Play Store app (microG Companion here), however this doesn't cover apps installed from F-Droid or other sources.

Luckily, Android Auto offers a hidden developer option to allow unknown sources. To enable it:

1. Open Settings -> Connected devices -> Connection preferences -> Android Auto
1. Scroll down to the end of the page
1. Tap on "Version" until you get an indicator telling you that you've enabled developer options
1. Tap on the three dots on the top right corner, then developer options
1. Enable "Unknown sources"

Feel free to contact us at [[community]] for any questions or concerns.
