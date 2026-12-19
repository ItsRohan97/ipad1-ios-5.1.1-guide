# Making a Jailbroken iPad 1 (iOS 5.1.1) Usable

A step-by-step guide to getting YouTube and some apps working on an iPad 1.

## ⚠️ Warning before you start

Jailbreaking an Apple device goes against Apple’s terms and conditions and **voids the warranty**. It can also cause instability, app crashes or data loss. Everything in this guide is done at your own risk, so back up your data first. This guide is for educational purposes only.

## What you’ll need

- An iPad 1
- A laptop or computer (for Step 1 only)
- Wi-Fi on the iPad (needed for the Cydia and Veteris steps)

## Step 1: Back up, flash and jailbreak

1. **Back up everything** on the iPad to a laptop or computer.
2. **Install iTunes 12.13.12.3** (the specific version matters). It includes Apple Mobile Device Support, which 3uTools needs. You can also get it through 3uTools. You can check your version under Help → About iTunes.
3. **Open 3uTools** and flash the firmware **iOS 5.1.1 (9B206)**, which is available inside the software. Flashing erases the data on the iPad, so finish your backup first, and make sure the iPad is charged.
4. **Jailbreak** the iPad using 3uTools once the flash is done. You only need to jailbreak once; there’s no need to re-jailbreak afterwards.
5. **If 3uTools doesn’t show the device as jailbroken**, don’t do anything else. Just restart both the computer running 3uTools and the iPad, then check again.
6. **Install AppSync from 3uTools.** After the restart, 3uTools offers an AppSync option. Install it first, before doing anything else.
7. **Confirm it worked.** Cydia is on the iPad’s home screen, and 3uTools shows the device as jailbroken.

**Disconnect the iPad from your laptop or computer now.** Everything from here on is done on the iPad alone.

## Step 2: Install root certificates (fixes HTTPS errors)

**Do not open Cydia yet.**

1. Open **Safari** on the iPad and go to **https://tlsroot.litten.ca/**
2. Install the **signed iOS bundle (iOS 5+)**.
3. Then install **every individual certificate** from the page, one at a time.
   - Go slowly and carefully.
   - Make sure each certificate is installed.
   - **Do not install any certificate twice.**

> **Note:** Root certificates decide which websites the iPad trusts. Only install them from the source linked above, and keep this iPad for casual use. Don’t use it for banking or other sensitive logins.

## Step 3: Open Cydia

1. Now open **Cydia** for the first time.
2. When it asks what kind of user you are, choose **Developer**. This gives you access to all packages and sources.
3. Cydia will then prompt you to install updates. Install **all** of the updates, not just the essential ones.

### How to add a source in Cydia

1. Open **Cydia** and go to **Sources**.
2. Tap **Edit**.
3. Tap **Add**.
4. Enter the repo/source address.
5. Tap **Add Source**.
6. Tap **Done**, in the same place where **Edit** was. Your source is now added.

## Step 4: Add the first repo and install AppSync Unified

1. In Cydia, add this source: **https://lukezgd.github.io/repo/**
2. From that repo, install **AppSync Unified**. (This is in addition to the AppSync you installed from 3uTools earlier.)
3. When Cydia prompts you to **restart SpringBoard**, do it.

## Step 5: Add the second repo and install Veteris

1. In Cydia, add this source: **https://repo.victorlobe.me**
2. From that repo, install **Veteris**.

**What is Veteris?** It’s an alternative to the App Store for this iPad. You can install apps from it.

### How to install an app with Veteris

1. Open **Veteris** and tap the **search** option.
2. Search for the app you want and tap it.
3. Check the details. Under **Devices** it must say **iPad** or **Universal**, not iPhone or anything else.
4. Tap **Get**.
5. Sometimes you’ll need to tap **Install App**, **Install** or a **down arrow** in the same place where you tapped Get. Tap it again.
6. You’ll then get the option to download a **specific version** of the app. Select the one you want.
7. You can see the progress in **Downloads**.

## Step 6: Get YouTube working

1. In Cydia, add this source: **https://cydia.preloading.dev**
2. Open the **TubeReplacer** page in Cydia and check which YouTube version it needs.
3. Open **Veteris** and install that version of the YouTube app.
4. Back in Cydia, install **TubeReplacer**.
5. If Cydia prompts you to restart SpringBoard, do it. If it doesn’t, leave it alone.
6. Open YouTube. It will work.

## If YouTube crashes

YouTube may crash sometimes. **Don’t panic.** The iPad 1 has very limited hardware, and YouTube doesn’t let you control the stream quality. When the quality goes up a bit, the app can crash.

To fix it:

1. Open **Settings → Extensions → TubeReplacer**.
2. Go to **Video Stream**.
3. Try the options and keep the one where YouTube crashes least or stays stable.

### Video stream options in TubeReplacer

- HQ (Web)
- HQ (Mobile Web)
- Adaptive (VisionOS)
- 360p (Samsung TV)
- 360p (Simple TV)
- kevinf100’s TubeRepair server
- Custom URL

Try them one by one and keep the one where YouTube is the most stable for you.

## A note on logins

This iPad runs very old software. **I recommend not logging into any app.** If an app requires a login, you do it at your own risk.

## What works and what doesn’t

Many apps and games may or may not work on the iPad 1. Some load for a while and then crash. They have potential, but it usually isn’t worth the effort. If an app crashes right away or after loading, that app or that version can’t run on this hardware, so delete it and move on.

## If something goes wrong

If something goes wrong, flash iOS 5.1.1 again with 3uTools and start over. In rare cases the iPad can get stuck in DFU mode. You can get out of it from 3uTools by following the on-screen steps.

## Credits

Thanks to the people behind the tools and sources used in this guide:

- 3uTools
- tlsroot.litten.ca (root certificates)
- lukezgd (https://lukezgd.github.io/repo/)
- https://repo.victorlobe.me (Veteris)
- https://cydia.preloading.dev (TubeReplacer)
- kevinf100 (TubeRepair server)
- The developers of AppSync Unified, Veteris and TubeReplacer
