---
title: CalyxOS community update - a sneak peek of our project roadmap
date: 2026-11-19
---

* An official introduction to the CalyxOS Web Installer, now easier to use on more devices
* The CalyxOS roadmap in the next quarter, including upcoming improvements and feature plans
* An end of life (EOL) explainer for extended support devices

It has been more than three months since CalyxOS resumed releases with 7.2.2.0 and we are back to business (and updates!) as usual. As a community-driven project, we are rolling out periodic high-level project updates to address suggestions and questions from our users and contributors. This post is the first in the series. Below, you will find some tips for installing CalyxOS, and our roadmap for the next quarter.

### CalyxOS 8 on Android 17

We rolled out CalyxOS 8 to all supported devices in the beginning of October. You may have read the details in our regular release posts. If not, you can find the highlights [here](https://calyxos.org/news/2026/10/01/android-17-is-here/). Changes include substantial updates for our device-flasher and improvements for our web-based installing experience. The Web Installer is now much easier to use and can accommodate an expanded set of devices.

#### CalyxOS Web Installer: a proper introduction

We built the Web Installer so that you don't have to deal with command lines and verifying downloads yourself to get CalyxOS up and running; instead, simply install CalyxOS directly from your browser. We are working to bring the Web Installer to all CalyxOS supported devices, but it can already be used for all our current Motorola and Pixel devices in any Chromium-based browser that supports WebUSB such as Microsoft Edge, Chrome or Brave.

To get started, [check if CalyxOS supports your device](/install/). When you find your device, click to see all installation methods. If the Web Installer is available, its button will appear at the top, labeled "Install from Browser (recommended)". All you need is a good USB cable and "OEM unlocking" enabled on your device. The installer then guides you through each key step, from downloading the latest stable CalyxOS version to installing it and relocking the bootloader. Why relock the bootloader? It prevents the operating system (OS) from being tampered with without your knowledge.

Based on popular questions from our community channels, we added a section at the top of the [Install page](/install/) to highlight important install notes. Please read that section carefully as it can significantly impact your experience with CalyxOS. As always, back up your data first, since installing a new OS will wipe your phone.

**As a reminder, if you have a Fairphone or SHIFTphone, please use the device-flasher instead.** We will share an update as soon as we make the Web Installer available for these devices.

### Our project roadmap

One of the most popular questions we hear these days is "What is your plan going forward?" Here is what is in the works and what we have planned for the next few months:

#### Fast and reliable updates

You have heard it a thousand times: CalyxOS is a free and open source OS that makes privacy and security easy for everyday users. As soon as we have access to security patches, we prioritize getting them to you. That also means that if we don’t have access to proprietary components or device security patches, we can’t ship them. For the fastest security updates, switch your update channel to "Security express".

In the last few weeks, we have released reverse-engineered Android 17 QPR1 ports for the Pixel 6, 7, 8, and 9 series. The platform codebase remains on the initial Android 17 release since the QPR1 source code is not officially on AOSP, but these ports let us ship the latest versions of the proprietary components (such as firmaware and drivers) from the QPR1 release to these devices rather than relying on older ones. Next up is QPR2: its source is expected to be released in December and we are preparing for it now. We will post calls for testing QPR2 (and new devices!) on our [CalyxOS Testers Matrix channel](https://matrix.to/#/#calyxos-testers:matrix.org), so please keep an eye on it if you are interested in contributing to CalyxOS!

#### Feature highlights

* **Panic button**: the old panic button shipped in CalyxOS 6 was built on [Ripple](https://guardianproject.info/apps/info.guardianproject.ripple/). In July, we decided to not come back with the full app while we re-explored our community's needs and use cases in emergency situations. So far, we have run UX research workshops with several user groups and are redesigning it as a quick, reliable trigger for when you need to urgently hide or remove sensitive data and apps.

* **Setup Wizard**: we are optimizing the flow and interface information design of the Setup Wizard. Soon you will see a refreshed look, a smoother workflow and clearer instructions to help you get started.

* **CalyxOS App Updater**: this is our updater for key system apps such as CalyxOS Chromium and microG. These apps are built and signed with our HSM-backed Calyx keys. The App Updater allows us to ship updates straight to you without waiting for a full OS release so you get faster, automatic security fixes for these system apps.

* **CalyxOS Chromium**: in the coming months, we plan to restore several critical security and privacy features to our browser that were temporarily removed due to team capacity. These staged updates will be delivered through the App Updater mentioned above.

#### Our device support plan and EOL notes

New devices we added recently:

* **Pixel 10a**: added to our device list starting with CalyxOS 8 (Android 17).

* **Fairphone Gen. 6 and 6+**: after the beta phase, we are now officially supporting Fairphone Gen. 6. Additionally, we are pleased to announce that our support covers Fairphone Gen. 6+ as well.

Regarding our latest EOL dates for current supported devices, Android 18 will require a newer kernel than what some of the devices can reach without significant porting and maintenance. For now, we have decided to extend support for these phones to Android 17 QPR2. While it may be possible to port the kernel, kernel updates alone are not enough to make these phones secure. The device bootloader, modem, and other proprietary firmware would still be years out of date, which doesn't meet our standard for keeping a phone private and secure.

* **Extended support devices**: this includes the Pixel 4a 5G, Pixel 5, Pixel 5a 5G, and moto g52, g42, g32. Support for these devices will continue to February 2027. We will keep assessing if we can feasibly extend it further.

* **Fairphone 4**: this device will share the same EOL date as the other extended support devices. If it continues to get stock security updates, we may continue with limited, security-patch-only updates afterwards.

Looking ahead, we have heard from many of you about supporting more devices, including devices from the Pixel 10 series. We are working on it and will share more on our Device Support page.

### The CalyxOS team update

We are happy to welcome three new software developers to the CalyxOS project! Deepa is focused on bringing Chromium updates and patches along with other app work. Nick, a longtime LineageOS contributer, brings a wealth of experience in device ports and bring up which will help speed up updates and optimize our device support. Swetha will be working on platform-level features and support, many of which include the exciting plans detailed above! Please join us in welcoming them.

### CalyxOS Privacy Champion membership

We also have some exciting news: the Calyx team is working hard to bring back the CalyxOS Privacy Champion membership. By donating and becoming a CalyxOS Privacy Champion, you can support our work building accessible privacy and security tools. New people signing up for this membership will receive a Pixel 10a with CalyxOS pre-installed! Stay tuned for more updates on [calyx.org](https://calyx.org/)!

### Help us improve

Our [Matrix channels](/community/#main-channels) can be found in the Matrix public directory now. For reporting an issue (bugs or feature request), you can use the templates on [GitLab](https://gitlab.com/CalyxOS/calyxos/-/issues/new). We also have a [subreddit](https://www.reddit.com/r/CalyxOS/) and other social media accounts, listed on our [community page](/community/). We look forward to meeting you there!

