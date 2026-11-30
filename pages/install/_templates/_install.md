---
title: Install on {{name}}
description: From a {{os_name}} computer
toc: true
---

<strong>[[Install => install]]</strong> / <strong><a href="/install/devices/{{codename}}/">{{name}}</a></strong>

{% if antirollback_update_pending %}
## Downloads temporarily removed
Downloads for this device have been temporarily removed <a href="{{antirollback_update_pending_link}}">pending an antirollback update</a>.
{% endif %}

## Terminology

* **Factory Image**: This is a zip file that contains the entire CalyxOS operating system to be installed on your device.
* **Flashing**: On Android devices, installing a new operating system is called "flashing", because it writes a new factory image to the device's flash memory.
* **Android Device**: The device that you are installing CalyxOS on to.
* **Host Computer**: The {{os_name}} computer used to send commands to the Android Device. You will connect this computer to the Android device and run device-flasher to install CalyxOS.
* **Fastboot**: A mode of the Android device needed to install a custom Operating System. At various stages, you will be asked to put your Android device in [[fastboot]] mode.

## Prepare your Android device

There are a few things you must do to prepare your device to accept a new operating system:

#### Remove SIM card

On brand new devices, especially those obtained from a carrier, it's better to remove the SIM card from the device before starting it for the first time, to help with the "OEM Unlocking" step below.

#### Remove all Google accounts (FRP)

Google's FRP (Factory Reset Protection) is a mechanism to protect stolen devices from being used without the rightful owner. Unfortunately, FRP does not work with CalyxOS, and can cause troubles when it comes time to relock the bootloader or use the system.

While we've restored some logic to automatically disable it in CalyxOS, your safest bet is to remove your accounts before installation, in **Settings** &rarr; **Accounts...** (menu varies by Android version)

#### Enable Developer Options

**Settings** &rarr; **About Phone** &rarr; tap **Build number** 7 times

#### Enable OEM Unlocking

**Settings** &rarr; **System** &rarr; **Developer Options** &rarr; **OEM unlocking**

This step might fail if there is no internet connection. In that case, connect to a WiFi network and then try again.

\{% if site.data.install.{{brand}}.pre_unlock_notes \%}
\{% include \{{site.data.install.{{brand}}.pre_unlock_notes\}} \%}
\{% endif \%}

## Prepare your host computer

\{% include install/{{os_codename}}_notes.md \%}

\{% include install/flasher.md os="{{os_codename}}" \%}

### Download factory image

{% if antirollback_update_pending %}
<a class="btn">Downloads temporarily removed</a>
{% else %}
<a class="btn" href="{{factory_link}}">Download CalyxOS Image</a>


Save this image in the same directory as device-flasher. This image will **only** work for **{{name}} ({{codename}})**. Any attempt to install this image on a different device model may brick (destroy) the Android device.

Do not extract or rename the zip, simply copy it as-is.

Once downloaded, the next step is to verify the image. This step is optional, but verification helps ensure that you downloaded the image correctly, and that you got the correct image.

#### Verify Digest

To verify the image, open a terminal window on the host computer where you saved the image and run the command:

\{% assign image = "{{factory_link}}" | split: "/" | last \%}
\{% include install/{{os_codename}}_image_digest.md filename=image \%}

And ensure the result says `{{factory_sha256}}`. This is the unique digest of the image file. If it doesn't match, then you have a corrupted or incorrect file.
{% endif %}
## Install CalyxOS

### Run device-flasher

Now you are ready to install. Ensure that both the CalyxOS image and device-flasher are in the same directory.

Run device-flasher per the below instructions and then follow the steps shown on the computer screen.

\{% include install/{{os_codename}}_run.md \%}

### Unlock the bootloader

At some point in the installation process, it will ask you to unlock the bootloader.

NOTE: if the bootloader is already unlocked, you will not see the unlock bootloader menu and installation will proceed automatically without you needing to touch anything.

The bootloader unlock menu looks like this:

<img src="../../../unlock-bootloader.jpg">

Press a **volume key** to select **UNLOCK THE BOOTLOADER** option. Then press the **power key** to activate that option.

\{% if site.data.install.{{codename}}.unlock_notes \%}
\{% include \{{site.data.install.{{codename}}.unlock_notes\}} \%}
\{% endif \%}

### Lock the bootloader

CalyxOS is designed to run with a locked bootloader. We support Verified Boot with a custom key, on all of our supported devices. At the end of the process, device-flasher will prompt you to relock the bootloader, and the instructions are the same as unlocking.

Modifying the system in any way before relocking can cause a brick to your device, for that reason, we do not support rooting or any other sort of system modification.

NOTE: some devices like Fairphones may have the device-flasher stuck after relocking, this is normal, and is due to the fact they will restart after unlocking, and device-flasher won't be able to check if it is indeed relocked. You can close it without issues.

### Success?

Once device-flasher is finished, you should now have a fully functional CalyxOS device. If not, please see our [[community]] page for where you can post your questions.

## Troubleshooting

#### Error running device-flasher

If you get a mysterious error when running device-flasher, or if device-flasher hangs, it may be a USB problem. Try connecting to a different USB port on your computer (yes, not all USB ports are created equal) or a different USB cable.

\{% if site.data.install.{{brand}}.troubleshooting \%}
\{% include \{{site.data.install.{{brand}}.troubleshooting\}} \%}
\{% endif \%}

## Back to Stock

If you would like to return to the default operating system, please see [[stock]].

## Security Notes

\{% include install/security_notes.html \%}
