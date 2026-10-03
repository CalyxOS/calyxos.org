---
title: App Compatibility
description: Common concerns around attestation and app compatibility
toc: true
---

## Device attestation
Device attestation is a way for an app to ask if a phone and it's software is legitimate. Your phone answers with the creation of proofs, like a signed report on it's own state with details like what operating system (OS) it runs and whether it's been modified. The app, or the server behind it, then decides whether or not to trust your device based on those proofs.

A common use of device attestation is fighting spam and bot activity, however it is also used by banking and government apps as a "security measure" on Android devices.

### Play Integrity
The main name when we talk about attestation in Android is [Play Integrity](https://developer.android.com/google/play/integrity) which is Google’s solution,  and only approves operating systems by OEMs (device manufactorers) who include Google's app suite, including Google Play Services.

Aside from the accessibility of Play Integrity to non-Google systems, Play Integrity is not necessarily bad. However, the problem is how its used by some applications: many apps treat not certified by Google as unsafe, and lock out secure, privacy respecting OSes like CalyxOS while doing little to stop dedicated attackers.

Play Integrity is the biggest obstacle to app compatibility with CalyxOS and other Android-based operating systems. Apps would work fine without it, however we are locked out by every app/server that decides to opt-in to using Play Integrity.

Play Integrity has three attestation levels:
- BASIC: The device passes basic checks for tampering. This level is the easiest to spoof and CalyxOS reaches BASIC.
- DEVICE: This level requires Google approving the OS (i.e. certification). On newer Android versions, this also requires a locked bootloader with booting setup that Google recognizes. CalyxOS isn't certified by Google so it doesn't pass, even though it runs with a locked bootloader.
- STRONG. Requires [hardware attestation](https://developer.android.com/privacy-and-security/security-key-attestation) which uses secure hardware on your device to create a proof of the OS running on your device, and cannot be easily spoofed.

#### Getting Play Integrity to work in CalyxOS
CalyxOS doesn't include Google's Play Services. Instead, it ships with [microG](https://calyxos.org/docs/guide/microg/), an open source implementation of Play Services, which you can choose to turn on or off per profile.
microG reimplements the Play Integrity API, and attestation can be enabled under microG Settings → Device attestation. We do not enable it by default. It’s worth noting that enabling this option will download a proprietary binary from Google for performing the attestation.
However, since around [December 2025](https://github.com/microg/GmsCore/issues/3198), Google also now requires app license verification to get a result from Play Integrity, without it, not even the BASIC level passes.
To get it to work, follow these steps:

1. Enable microG in CalyxOS.
2. Enable “Answer license verification requests” in microG Settings → Play Store services.
3. Optionally, also enable “Automatically add free apps to library’ on the same page.
4. Enable “Device attestation” in microG settings.
5. Log into a Google account in microG Settings.
6. Log into Aurora Store with the same Google account.
7. Reinstall your app again from Aurora Store.
8. Reboot the device.

A good app to check if Play Integrity is working is [Play Integrity API Checker](https://play.google.com/store/apps/details?id=gr.nikolasspyr.integritycheck).On CalyxOS , the expected result is that BASIC passes, but DEVICE and STRONG don’t.

#### Not everything is Play Integrity
If you’re having issues with banking, e-ID, or payment apps, it’s not _always_ Play Integrity at fault.
These apps might use other checks like:

- Root detection
- Build type checking (CalyxOS uses “user” builds, while most other custom ROMs use “userdebug”)
- License verification only, without Play Integreity Services
- Checking of installation source (CalyxOS spoofs apps installed with Aurora Store as if they were installed by the Play Store)
- Invasive checking of apps installed and their installation sources
    - Some apps may not like that other apps are configured as accessibility services/keyboards, as it allows those apps to see the screen and take actions on behalf of the user

An app may not always be clear as to what is failing: they may just log you out, give a vague error, crash when opened or behave oddly. When that is the case, the best thing to do go through the list above and check each item. Of course, some apps will always require DEVICE and STRONG integrity, and as such will not work on CalyxOS.

#### Not all banks enforce it
Many of our users have no issues using banking apps, as their banks do not enforce aggressive attestation like Play Integrity.

## How do I know if an app I need/want to use will work?
A very useful resource is [Plexus](https://plexus.techlore.tech/): a crowdsourced compatibility database for devices running microG, which spans across many alternative operating systems. Users share any needed steps to get apps working, and their experience with the app. It has an F-Droid app where you can see the reviews for the apps or help contribute to it when you're using CalyxOS!
