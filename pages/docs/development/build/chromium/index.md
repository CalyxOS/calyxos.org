---
title: Building CalyxOS's Chromium fork
nav_title: Build Chromium
redirect_from:
   - /contribute/build/chromium/
   - /development/build/chromium/
---

<style>
  .highlighter-rouge, .highlight, pre, pre *, code { background: #eee !important; color: #333 !important; font-weight: normal !important; }
</style>

Chromium is the default browser in CalyxOS, and it also provides the WebView that many apps use to show web content. It has its own build system, so it is built separately from the rest of the OS.

This guide starts from an empty folder and ends with APKs you built yourself. CalyxOS usually tracks the stable release of Chrome for Android. At the time of writing, the CalyxOS patches are for version 160.0.8195.60.

### Requirements

* An x86-64 Linux machine. Building on Windows or macOS is not supported.
* At least 16 GB of RAM is recommended. More RAM and more CPU cores make the build much faster.
* At least 100 GB of free disk space, preferably on an SSD.
* `git` 2.46 or newer (check with `git --version`), `python3` and `curl`.

The first download and the first build can each take several hours.

Git needs a name and email address to apply the patches. If you have not set them before:

```shell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Get the Chromium source

1. Install `depot_tools`, the set of tools Chromium uses to download and build its code:

   ```shell
   mkdir -p ~/chromium
   cd ~/chromium
   git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
   export PATH="$HOME/chromium/depot_tools:$PATH"
   ```

   Run the `export` line again in every new terminal, or add it to your `~/.bashrc`.

2. Download Chromium for Android:

   ```shell
   cd ~/chromium
   fetch --nohooks android
   ```

3. CalyxOS builds use Chromium's optimization profiles, which are not downloaded by default. Open `~/chromium/.gclient` in a text editor and change the `custom_vars` entry to:

   ```python
   "custom_vars": {
     "checkout_pgo_profiles": True,
   },
   ```

4. Install the packages needed for the build:

   ```shell
   cd ~/chromium/src
   build/install-build-deps.sh
   ```

### Get the CalyxOS patches

```shell
cd ~/chromium
git clone https://gitlab.com/CalyxOS/platform_external_calyx_chromium -b main
```

### Check out the matching version

The patches only apply to the Chromium version they were made for. Find that version:

```shell
cd ~/chromium
grep android_default_version_name platform_external_calyx_chromium/build/patches/LAST-Add-build-args.patch
```

Set `V` to the version shown, then check it out and download its dependencies:

```shell
export V=160.0.8195.60  # Replace this with the version shown above
cd ~/chromium/src
git fetch origin refs/tags/$V:refs/tags/$V
git checkout -b calyxos-$V $V
gclient sync -D
gclient runhooks
```

### Apply the patches

```shell
cd ~/chromium/src
for i in $(cat ../platform_external_calyx_chromium/build/*_patches_list.txt); do
  git am ../platform_external_calyx_chromium/build/patches/$i || break
done
```

If a patch fails, the loop stops there. Run `git am --abort` and check that `V` matches the version from the previous step.

### Configure the build

The patches add an `args.gn` file with the CalyxOS build configuration. Copy it to the output folder:

```shell
cd ~/chromium/src
mkdir -p out/Default
cp args.gn out/Default/args.gn
gn gen out/Default
```

The default is a 64-bit ARM build (`target_cpu="arm64"`), which is right for most current Android phones. To build for something else, change `target_cpu` in `out/Default/args.gn` and run `gn gen out/Default` again.

### Build

```shell
cd ~/chromium/src
autoninja -C out/Default chrome_public_apk system_webview_apk system_webview_shell_apk
```

If the build is interrupted, run the same command again and it continues where it stopped.

The finished APKs are in `~/chromium/src/out/Default/apks/`:

| File | What it is |
| --- | --- |
| `ChromePublic.apk` | The Chromium browser |
| `SystemWebView.apk` | The WebView used by other apps |
| `SystemWebViewShell.apk` | A small app for testing WebView |

### Use your build

#### Install the browser on a device

```shell
cd ~/chromium/src
adb install out/Default/apks/ChromePublic.apk
```

This does not work on a device running an official CalyxOS release. Chromium is already installed there and is signed with the CalyxOS key, so Android rejects an APK signed with a different one. Include your APKs in your own CalyxOS build instead.

#### Include it in a CalyxOS build

Copy the APKs into your CalyxOS source tree, then build the OS as usual. This assumes the source tree is on the same computer. If it is on another one, use `scp` instead of `cp`:

```shell
cp ~/chromium/src/out/Default/apks/*.apk ~/calyxos/android17/prebuilts/calyx/chromium/arm64/
```
