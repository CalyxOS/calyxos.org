---
title: Aurora Store Security
---

Aurora Store is an open-source client for the Play Store. It uses Google's official Play Store services, and does not proxy, or get in the middle of downloading an app.
Aurora offers the option of using Anonymous accounts, these are shared accounts for which Aurora shares tokens, which means you do not need to create a Google account in order to get the app you need.

Your IP address is still seen by the Aurora and Google Play servers, so you may want to use a VPN to anonymize it. Additionally, it may be possible for Google to fingerprint your device from details such as the device model, and what apps installed are queried when checking for updates.

App stores cannot modify the fundamental security model of the Android operating system: When installing an update, the new app will only be accepted if verified to be from the same developer as the original version of the app. However, Android also always accepts the identity of the developer when first installing a new app, which is why it is important that the app repositories are not compromised.

When it comes to security, Aurora Store has:

    - Always directly gotten apps from official servers.
    - Since [version 4.6.1](https://gitlab.com/AuroraOSS/AuroraStore/-/releases/4.6.1), implemented certificate pinning.
    - Since [version 4.8.5](https://gitlab.com/AuroraOSS/AuroraStore/-/commit/f4eb7064412487edae0ba06b6d71d001590f6fd4), implemented verifying [signed security metadata](https://android-developers.googleblog.com/2018/06/google-play-security-metadata-and.html?m=1) from Play.

It is important to highlight that ultimately, you're navigating apps from the Play Store, and that you **must be vigilant** about the apps themselves. The Play Store is known for allowing adware and spyware, and overall poorly made proprietary apps.
Beware of "cleaners", weather apps, QR code scanners, PDF readers, and other apps in **ads or sponsored content**. Aurora Store has an extra confirmation when another app tries to open a link in it, such as if you came from a social media ad, in order to help you with that.

As a general rule of thumb, for simple tools, try looking for options in F-Droid instead. For closed services, use Aurora.
